# UIAutomator2 服务器端实现详解

本文档详细说明 uiautomator2 服务器端（设备端）的实现机制、通信协议和生命周期管理。

## 架构概览

### 双端架构

uiautomator2 采用客户端-服务器架构：

```
┌─────────────────┐         HTTP/JSONRPC          ┌──────────────────┐
│   Python Client │ ◄──────────────────────────►  │  Android Device  │
│  (uiautomator2) │    ADB Socket Connection      │  (u2.jar Server) │
└─────────────────┘                                └──────────────────┘
       ↓                                                     ↓
   发起请求                                            执行 UiAutomator
   解析响应                                            返回结果
```

### 服务器组件

**设备端服务器**：
- **实现语言**: Java
- **项目地址**: https://github.com/openatx/android-uiautomator-server/
- **当前版本**: 2.4.0 (见 `version.py`)
- **运行方式**: 通过 `app_process` 启动 u2.jar
- **服务端口**: 9008 (默认)
- **通信协议**: HTTP + JSONRPC 2.0

**关键文件**：
- `u2.jar`: Java 服务器可执行文件 (版本 0.2.2)
- 位置: `/data/local/tmp/u2.jar` (设备上)

## 核心实现

### 1. 服务器启动流程 (core.py:223-237)

```python
def start_uiautomator(self):
    """启动 uiautomator2 服务器"""
    with self._lock:
        # 1. 推送 u2.jar 到设备
        self._setup_jar()

        # 2. 检查现有进程
        if self._process:
            if self._process.pool() is not None:
                self._process = None

        # 3. 检查服务是否已存活
        if not self._check_alive():
            # 4. 启动新进程
            self._process = launch_uiautomator(self._dev)
            # 5. 等待服务就绪
            self._wait_ready()
```

#### 启动命令 (core.py:68-74)

```bash
CLASSPATH=/data/local/tmp/u2.jar app_process / com.wetest.uia2.Main
```

**说明**：
- `CLASSPATH`: 指定 JAR 文件路径
- `app_process`: Android 系统工具，用于启动 Java 进程
- `/`: 工作目录
- `com.wetest.uia2.Main`: Java 主类入口

### 2. JAR 文件管理 (core.py:239-246)

```python
def _setup_jar(self):
    """推送 u2.jar 到设备"""
    with with_package_resource("assets/u2.jar") as jar_path:
        target_path = "/data/local/tmp/u2.jar"
        # MD5 校验，避免重复推送
        if self._check_device_file_hash(jar_path, target_path):
            logger.debug("file u2.jar already pushed")
        else:
            logger.debug("push %s -> %s", jar_path, target_path)
            self._dev.sync.push(jar_path, target_path, check=True)
```

#### 文件完整性校验 (core.py:248-258)

使用 MD5 哈希校验确保文件正确性：

```python
def _check_device_file_hash(self, local_file, remote_file) -> bool:
    """检查远程文件 MD5 是否匹配"""
    # 1. 计算本地文件 MD5
    md5 = hashlib.md5()
    with open(local_file, "rb") as f:
        md5.update(f.read())
    local_md5 = md5.hexdigest()

    # 2. 获取设备文件 MD5
    # 优先使用 toybox md5sum，降级到 md5 命令
    output = self._dev.shell(["toybox", "md5sum", remote_file])
    if "toybox" in output and "not found" in output:
        output = self._dev.shell(["md5", remote_file])

    return local_md5 in output
```

### 3. 进程管理

#### MockAdbProcess (core.py:31-65)

模拟进程对象，管理 ADB shell 连接：

```python
class MockAdbProcess:
    """ADB 连接的进程包装器"""

    def __init__(self, conn: adbutils.AdbConnection):
        self._conn = conn
        self._event = threading.Event()
        self._output = bytearray()

        # 后台线程读取输出
        def wait_finished():
            try:
                while chunk := self._conn.conn.recv(1024):
                    logger.debug("MockAdbProcess: %s", chunk)
                    self._output.extend(chunk)
            except:
                pass
            self._event.set()

        t = threading.Thread(target=wait_finished, daemon=True)
        t.name = "wait_adb_conn"
        t.start()

    @property
    def output(self) -> bytes:
        """获取进程输出"""
        return self._output

    def wait(self) -> bool:
        """等待进程结束"""
        return self._event.wait(timeout=3)

    def kill(self):
        """终止进程"""
        self._conn.close()
        self.wait()
```

#### 服务就绪检测 (core.py:260-288)

等待服务器启动并检测异常：

```python
def _wait_app_process_ready(self, timeout: float):
    """等待服务器进程就绪"""
    deadline = time.time() + timeout
    output_buffer = ''

    while time.time() < deadline:
        output = self._process.output.decode("utf-8", errors="ignore")
        output_buffer += output

        # 检测错误情况
        if "already registered" in output:
            raise AccessibilityServiceAlreadyRegisteredError(output)

        if self._process.pool() is not None:
            raise LaunchUiAutomationError("server quit unexpectly", output_buffer)

        # 心跳检测
        if self._check_alive():
            return

        time.sleep(.5)

    raise LaunchUiAutomationError("server not ready", output_buffer)
```

**服务器启动日志示例**：

正常启动：
```
[server] INFO: [UiAutomator2Server] Starting Server
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
```

异常情况：
```
java.lang.IllegalStateException: UiAutomationService already registered!
```

### 4. 心跳检测 (core.py:290-295)

通过 `/ping` 端点检查服务存活：

```python
def _check_alive(self) -> bool:
    """检查服务器是否存活"""
    try:
        response = _http_request(self._dev, self._device_server_port, "GET", "/ping")
        return response.content == b"pong"
    except HTTPError:
        return False
```

### 5. 服务器停止 (core.py:297-308)

```python
def stop_uiautomator(self, wait=True):
    """停止 uiautomator 服务"""
    with self._lock:
        if self._process:
            self._process.kill()
            self._process = None

    # 等待服务完全停止
    if wait:
        deadline = time.time() + 10
        while time.time() < deadline:
            if not self._check_alive():
                return
            time.sleep(.5)
```

**注意**：
- 使用 `atexit.register()` 注册清理函数，确保程序退出时停止服务
- 线程安全：使用 `threading.Lock()` 保护并发访问

## 通信协议

### 1. HTTP 连接层 (core.py:89-106)

#### AdbHTTPConnection

直接通过 ADB socket 建立 HTTP 连接：

```python
class AdbHTTPConnection(HTTPConnection):
    """基于 ADB 的 HTTP 连接"""

    def __init__(self, device: adbutils.AdbDevice, port=9008):
        super().__init__("localhost", port)
        self.__device = device
        self.__port = port

    def connect(self):
        """建立 ADB socket 连接"""
        try:
            # 创建到设备端口的 TCP 连接
            self.sock = self.__device.create_connection(
                adbutils.Network.TCP,
                self.__port
            )
        except adbutils.AdbError as e:
            raise HTTPError(f"Unable to connect to uiautomator2 server: {e}") from e
```

**优势**：
- 无需 atx-agent 中间层
- 直接访问设备端口，减少通信开销
- 支持 USB 和网络连接

### 2. HTTP 请求封装 (core.py:108-158)

```python
def _http_request(dev: adbutils.AdbDevice,
                  device_port: int,
                  method: str,
                  path: str,
                  data: Optional[Dict[str, Any]] = None,
                  timeout=10.0,
                  print_request: bool = False) -> HTTPResponse:
    """发送 HTTP 请求到 uiautomator2 服务器"""

    # 禁用 gzip 压缩（避免 nanohttpd 内存泄漏）
    headers = {
        'User-Agent': 'uiautomator2',
        'Accept-Encoding': '',  # 重要：防止 gzip 相关 bug
        'Content-Type': 'application/json'
    }

    with AdbHTTPConnection(dev, port=device_port) as conn:
        conn.timeout = timeout

        if not data:
            conn.request(method, path, headers=headers)
        else:
            conn.request(method, path, json.dumps(data), headers=headers)

        _response = conn.getresponse()

        # 分块读取响应
        content = bytearray()
        while chunk := _response.read(4096):
            content.extend(chunk)

        if _response.status != 200:
            raise HTTPError(f"HTTP request failed: {_response.status}")

        return HTTPResponse(content)
```

**关键点**：
- `Accept-Encoding: ''` - 禁用 gzip 压缩，避免 nanohttpd 资源泄漏
- 分块读取响应内容，支持大数据传输
- 超时控制，默认 10 秒

**调试模式输出** (当 `print_request=True`):
```
# http timeout=10.0
12:34:56.789 $ curl -X POST http://127.0.0.1:9008/jsonrpc/0 -d '{"jsonrpc":"2.0","id":1,"method":"deviceInfo","params":{}}'
12:34:56.890 Response >>>
{"jsonrpc":"2.0","id":1,"result":{"displayWidth":1080,"displayHeight":1920,...}}
<<< END timed_used = 0.101
```

### 3. JSONRPC 2.0 协议 (core.py:161-198)

#### 请求格式

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "deviceInfo",
  "params": {}
}
```

#### 响应格式

成功响应：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "displayWidth": 1080,
    "displayHeight": 1920,
    "sdkInt": 29,
    ...
  }
}
```

错误响应：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32001,
    "message": "UiObjectNotFoundException",
    "data": "java.lang.Exception: ...\n\tat ..."
  }
}
```

#### JSONRPC 调用实现

```python
def _jsonrpc_call(dev: adbutils.AdbDevice,
                  device_port: int,
                  method: str,
                  params: Any,
                  timeout: float,
                  print_request: bool) -> Any:
    """发送 JSONRPC 调用"""

    # 构建 JSONRPC 请求
    payload = {
        "jsonrpc": "2.0",
        "id": 1,
        "method": method,
        "params": params
    }

    # 发送 HTTP 请求
    r = _http_request(dev, device_port, "POST", "/jsonrpc/0",
                      payload, timeout=timeout, print_request=print_request)

    data = r.json()

    # 验证响应格式
    if not isinstance(data, dict):
        raise RPCInvalidError("Unknown RPC error: not a dict")

    # 处理错误
    if "error" in data:
        _handle_rpc_error(data, params)

    # 返回结果
    if "result" not in data:
        raise RPCInvalidError("Unknown RPC error: no result field")

    return data["result"]
```

#### 错误映射

服务器端的 Java 异常会被映射到 Python 异常：

```python
if "UiAutomation not connected" in r.text:
    raise UiAutomationNotConnectedError("UiAutomation not connected")

if "android.os.DeadObjectException" in message:
    raise UiAutomationNotConnectedError("android.os.DeadObjectException")

if "uiautomator.UiObjectNotFoundException" in message:
    raise UiObjectNotFoundError(code, message, params)

if "java.lang.StackOverflowError" in message:
    raise RPCStackOverflowError(f"StackOverflowError: {message}", params, stacktrace)
```

**异常层次结构** (exceptions.py):
```
BaseException
├─ RPCError
│  ├─ RPCUnknownError
│  ├─ RPCInvalidError
│  ├─ RPCStackOverflowError
│  └─ NormalError
│     ├─ XPathElementNotFoundError
│     ├─ UiObjectNotFoundError
│     └─ SessionBrokenError
└─ DeviceError
   ├─ HTTPError / HTTPTimeoutError
   ├─ ConnectError
   ├─ AdbShellError
   └─ UiAutomationError
      ├─ UiAutomationNotConnectedError
      ├─ AccessibilityServiceAlreadyRegisteredError
      └─ LaunchUiAutomationError
```

### 4. JSONRPC 包装器 (base.py:145-160)

提供便捷的方法调用接口：

```python
@property
def jsonrpc(self):
    """动态方法调用包装器"""
    class JSONRpcWrapper():
        def __init__(self, server: BasicUiautomatorServer):
            self.server = server
            self.method = None

        def __getattr__(self, method):
            self.method = method  # 捕获方法名
            return self

        def __call__(self, *args, **kwargs):
            http_timeout = kwargs.pop('http_timeout', HTTP_TIMEOUT)
            params = args if args else kwargs
            return self.server.jsonrpc_call(self.method, params, http_timeout)

    return JSONRpcWrapper(self)
```

**使用示例**：
```python
# 调用设备信息接口
d.jsonrpc.deviceInfo()

# 等价于
d.jsonrpc_call("deviceInfo", {}, timeout=300)

# 点击操作
d.jsonrpc.click(x=100, y=200)

# 获取配置
d.jsonrpc.getConfigurator()
```

### 5. 自动重连机制 (core.py:310-318)

```python
def jsonrpc_call(self, method: str, params: Any = None, timeout: float = 10) -> Any:
    """发送 JSONRPC 调用，失败时自动重启服务"""
    try:
        return _jsonrpc_call(self._dev, self._device_server_port,
                            method, params, timeout, self._debug)
    except (HTTPError, UiAutomationNotConnectedError) as e:
        logger.debug("uiautomator2 is not ok, error: %s", e)
        # 自动重启服务器
        self.stop_uiautomator()
        self.start_uiautomator()
        # 重试请求
        return _jsonrpc_call(self._dev, self._device_server_port,
                            method, params, timeout, self._debug)
```

**机制**：
- 检测到连接错误或 UiAutomation 断开时
- 自动停止并重启服务器
- 重新执行请求
- 对调用方透明

## 资源管理

### 1. Assets 目录结构

```
uiautomator2/assets/
├── u2.jar              # Java 服务器 (版本 0.2.2)
├── sync.sh             # 同步脚本
└── version.json        # 版本信息
```

### 2. 同步脚本 (assets/sync.sh)

自动下载最新的服务器组件：

```bash
#!/bin/bash
set -e

# 从 version.py 读取 APK 版本
APK_VERSION=$(cat ../version.py | grep apk_version | awk '{print $NF}')
APK_VERSION=${APK_VERSION//[\"\']/}
JAR_VERSION="0.2.2"

# 下载 u2.jar
function download_jar() {
    local URL="https://public.uiauto.devsleep.com/u2jar/$JAR_VERSION/u2.jar"
    https_proxy= curl -L "$URL" --output "u2.jar"
}

# 下载 APK
function download_apk() {
    local VERSION=$1
    local NAME=$2
    local URL="https://github.com/openatx/android-uiautomator-server/releases/download/$VERSION/$NAME"
    curl -L "$URL" --output "$NAME"
    unzip -tq "$NAME"  # 验证 APK 完整性
}

download_jar
download_apk "$APK_VERSION" "app-uiautomator.apk"

# 生成版本信息
cat > version.json <<EOF
{
  "com.github.uiautomator": "$APK_VERSION"
}
EOF
```

### 3. 资源访问 (utils.py:21-54)

```python
@contextlib.contextmanager
def with_package_resource(filename: str):
    """访问包内资源文件的上下文管理器"""
    try:
        from importlib.resources import as_file, files
    except ImportError:
        # Python < 3.9
        from importlib_resources import as_file, files

    # 1. 从包内查找
    anchor = files("uiautomator2") / filename
    with as_file(anchor) as f:
        if f.exists():
            yield f
            return

    # 2. 从可执行文件目录查找（支持 PyInstaller 打包）
    binary_path = pathlib.Path(sys.argv[0])
    if (binary_path / filename).exists():
        yield binary_path / filename
        return

    # 3. 从当前工作目录查找
    if (pathlib.Path.cwd() / filename).exists():
        yield pathlib.Path.cwd() / filename
        return

    raise FileNotFoundError(f"Resource {filename} not found")
```

**查找顺序**：
1. Python 包内资源（标准安装）
2. 可执行文件目录（PyInstaller/Nuitka 打包）
3. 当前工作目录（开发环境）

## 版本管理

### 版本信息 (version.py)

```python
# Python 客户端版本（由 Poetry 管理）
__version__ = '0.0.0'  # 动态版本

# Android 服务器 APK 版本
__apk_version__ = '2.4.0'

# Java 服务器 JAR 版本（在 sync.sh 中定义）
JAR_VERSION = "0.2.2"
```

### 版本兼容性

**APK 版本历史**：
- `2.4.0` - 当前版本
- `2.3.3` - 缩小悬浮窗
- `2.3.2` - 合并 PR，需要 atx-agent >= 0.10.0
- `2.3.1` - 支持 minicapagent, rotationagent, minitouchagent
- `2.2.0` - 添加 MinitouchAgent
- `2.0.0` - 移除 runWatchersOnWindowsChange，添加 floatWindow
- `1.x.x` - 早期版本

**重要变更**：
- 2.x.x: 使用 `android.app.Service` 替代 `IntentService`
- 2.x.x: 支持 Android Q (API 29+)
- 2.x.x: 添加 Toast 监听和悬浮窗支持

## 配置参数

### HTTP 超时 (_proto.py)

```python
HTTP_TIMEOUT = 300  # 秒，JSONRPC 默认超时
```

### 服务端口

```python
device_server_port = 9008  # 默认端口
```

### UiAutomator 配置

可通过 `setConfigurator` 方法配置：

```python
d.jsonrpc.setConfigurator({
    "waitForIdleTimeout": 100,      # 等待空闲超时 (ms)
    "waitForSelectorTimeout": 0,    # 等待选择器超时 (ms)
    "actionAcknowledgmentTimeout": 3000,  # 动作确认超时 (ms)
    "keyInjectionDelay": 0,         # 按键注入延迟 (ms)
    "scrollAcknowledgmentTimeout": 200    # 滚动确认超时 (ms)
})
```

**注意**：uiautomator2 默认将 `waitForIdleTimeout` 和 `waitForSelectorTimeout` 设置为 0，以防止客户端程序超时。

## 服务器端点

服务器提供以下 HTTP 端点：

### 基础端点

- `GET /ping` - 心跳检测，返回 "pong"
- `POST /jsonrpc/0` - JSONRPC 调用入口

### JSONRPC 方法

常用方法（通过 JSONRPC 调用）：

- `deviceInfo` - 获取设备信息
- `click(x, y)` - 点击坐标
- `swipe(startX, startY, endX, endY, steps)` - 滑动
- `dumpWindowHierarchy(compressed)` - 获取 UI 层级
- `exist(selector)` - 检查元素是否存在
- `getText(selector)` - 获取文本
- `setText(selector, text)` - 设置文本
- `takeScreenshot(scale, quality)` - 截图
- `setConfigurator(config)` - 设置配置
- `getConfigurator()` - 获取配置

完整的方法列表需要参考 android-uiautomator-server 项目文档。

## 最佳实践

### 1. 资源清理

```python
import atexit

# 自动注册清理函数
atexit.register(server.stop_uiautomator, wait=False)
```

### 2. 线程安全

```python
class BasicUiautomatorServer:
    _lock = threading.Lock()  # 类级别锁

    def start_uiautomator(self):
        with self._lock:  # 保护并发访问
            # ... 启动逻辑
```

### 3. 错误重试

```python
try:
    result = d.jsonrpc.someMethod()
except (HTTPError, UiAutomationNotConnectedError):
    # 自动重启并重试
    d.reset_uiautomator()
    result = d.jsonrpc.someMethod()
```

### 4. 调试

```python
# 启用调试模式
d.debug = True

# 输出详细的 HTTP 请求/响应
d.jsonrpc.deviceInfo()
# 会打印：
# 12:34:56.789 $ curl -X POST http://127.0.0.1:9008/jsonrpc/0 -d '...'
# 12:34:56.890 Response >>> {...}
```

## 常见问题

### 1. AccessibilityServiceAlreadyRegisteredError

**原因**: UiAutomation 服务已注册，通常在服务器异常退出时发生

**解决**:
```python
d.stop_uiautomator(wait=True)
d.start_uiautomator()
```

### 2. UiAutomationNotConnectedError

**原因**: UiAutomation 连接断开，可能由于系统重启或服务崩溃

**解决**: 自动重连机制会处理，或手动重启：
```python
d.reset_uiautomator()
```

### 3. LaunchUiAutomationError

**原因**: 服务器启动超时（默认 30 秒）

**可能原因**:
- 设备性能较差
- 系统资源不足
- 权限问题

**解决**:
- 检查设备开发者选项是否开启
- 确保有足够的存储空间
- 重启设备

### 4. HTTPTimeoutError

**原因**: HTTP 请求超时

**解决**:
```python
# 增加超时时间
d.jsonrpc.someMethod(http_timeout=60)

# 或全局配置
from uiautomator2._proto import HTTP_TIMEOUT
HTTP_TIMEOUT = 600  # 10 分钟
```

## 性能优化

### 1. 避免重复推送

使用 MD5 校验，避免每次连接都推送 u2.jar：

```python
def _check_device_file_hash(self, local_file, remote_file) -> bool:
    # 只在 MD5 不匹配时推送
```

### 2. 禁用 gzip 压缩

防止 nanohttpd 内存泄漏：

```python
headers = {
    'Accept-Encoding': '',  # 禁用压缩
}
```

### 3. 连接复用

使用上下文管理器复用连接：

```python
with AdbHTTPConnection(dev, port=9008) as conn:
    # 复用同一个 socket 连接
    conn.request(...)
```

### 4. 并发控制

使用线程锁防止并发启动：

```python
with self._lock:
    self.start_uiautomator()
```

## 调试技巧

### 1. 查看服务器日志

```python
# 启动服务后，查看输出
server._process.output.decode("utf-8")
```

### 2. 测试连接

```python
# 检查服务是否存活
server._check_alive()  # True/False

# 手动发送 ping
curl http://127.0.0.1:9008/ping  # 返回 "pong"
```

### 3. JSONRPC 调试

```python
# 启用详细日志
import logging
logging.basicConfig(level=logging.DEBUG)

# 或使用 debug 模式
d.debug = True
```

## 参考资源

- **android-uiautomator-server**: https://github.com/openatx/android-uiautomator-server/
- **adbutils**: https://github.com/openatx/adbutils
- **JSONRPC 2.0 规范**: https://www.jsonrpc.org/specification
- **Android UiAutomator**: https://developer.android.com/training/testing/ui-automator
- **nanohttpd**: https://github.com/NanoHttpd/nanohttpd
