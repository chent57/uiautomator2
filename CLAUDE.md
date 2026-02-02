# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

uiautomator2 is a Python library for Android automation. It consists of:
- **Python Client** (this codebase): HTTP client that communicates with the Android device
- **Device Server**: HTTP service running on Android based on UiAutomator (separate Java component)

The Python client sends HTTP/JSONRPC requests to the device server which executes UiAutomator commands.

## Development Setup

### Initial Setup
```bash
pip install poetry
poetry install  # Takes 3-5 minutes, installs dependencies in .venv/
```

### Common Commands

**Testing:**
```bash
poetry run pytest tests/ -v           # Unit tests (no device required, ~25 tests)
poetry run pytest mobile_tests/ -v    # Mobile tests (requires Android device via ADB)
make cov                              # Run coverage tests with reporting
```

**Code Quality:**
```bash
make format                           # Format code with isort (HANGING_INDENT, 120 char line length)
```

**Build:**
```bash
poetry build                          # Build distribution packages (wheel and sdist)
make build                            # Full build with dynamic versioning and asset sync
```

**CLI:**
```bash
poetry run uiautomator2 version       # Check CLI functionality
poetry run uiautomator2 console       # Interactive Python shell (requires device)
poetry run uiautomator2 --help        # See all CLI commands
```

**Development:**
```bash
make init                             # Download and install ApiDemos test APK
make sync                             # Sync assets (downloads APK/JAR files)
```

## Architecture

### Core Client-Server Communication

The library uses a **two-tier architecture**:

1. **Python Client Layer** (`__init__.py`, `core.py`, `base.py`):
   - Manages HTTP connections to device
   - Provides high-level Python API
   - Handles connection initialization and lifecycle

2. **JSONRPC Communication** (`core.py`):
   - `UiautomatorServer` class manages the device-side HTTP server
   - Uses `AdbHTTPConnection` for direct ADB socket connections
   - JSONRPC protocol for method calls to Android UiAutomator

3. **Device Abstraction** (`abstract.py`):
   - `AbstractUiautomatorServer`: Interface for server operations
   - `AbstractShell`: Interface for shell command execution
   - Allows different connection implementations

### UI Element Selection Hierarchy

The library provides **two main selection mechanisms**:

1. **Native UiAutomator Selectors** (`_selector.py`):
   - `Selector` class: Builds UiSelector-based queries
   - `UiObject` class: Represents selected UI elements
   - Direct mapping to Android UiSelector API
   - Methods: `text`, `resourceId`, `className`, `description`, etc.
   - Example: `d(text="Settings").click()`

2. **XPath Selectors** (`xpath.py`, 772 lines):
   - XML-based element selection using XPath expressions
   - `XPathSelector` class for building queries
   - `XMLElement` class for interacting with matched elements
   - More flexible than native selectors, supports complex queries
   - Example: `d.xpath('//*[@text="Settings"]').click()`

### Key Components

**Device Connection (`__init__.py`, 963 lines):**
- `Device` class: Main entry point for all operations
- `connect()` function: Creates device connections (USB or network)
- Manages device lifecycle, settings, and session state

**Input Handling (`_input.py`):**
- `InputMethodMixIn`: Keyboard and text input operations
- Manages Android IME (Input Method Editor)
- Clipboard operations, text sending, action buttons

**Gesture Control (`swipe.py`):**
- `SwipeExt` class: Extended swipe functionality
- Supports directional swipes with `Direction` enum
- Configurable scale and bounding box

**Watch Context (`watcher.py`, 324 lines):**
- Background monitoring for UI elements (popups, dialogs)
- Automatic clicking/handling of detected elements
- Threading-based polling every 2 seconds

**Screen Recording (`screenrecord.py`):**
- Wrapper around `adb shell screenrecord`
- Async video capture to device storage

**Image Operations (`image.py`, 353 lines):**
- Template matching for image-based automation
- Integration with Pillow for screenshots
- OpenCV format support for advanced image processing

### Extension System (`ext/`)

Modular extensions for additional functionality:
- `htmlreport/`: HTML test report generation
- `perf/`: Performance monitoring (CPU, memory, FPS)
- `info/`: Device information collection

### Asset Management

`assets/` directory contains required Android binaries:
- `app-uiautomator.apk`: Main UiAutomator service APK
- `app-uiautomator-test.apk`: Test APK
- `u2.jar`: Java component for device
- `sync.sh`: Script to download latest versions

Assets are bundled with the package and pushed to device during initialization.

## Testing Strategy

### Test Organization

1. **Unit Tests** (`tests/`, 7 files):
   - No device required
   - Test core Python logic, utilities, XPath parsing
   - Fast execution (~2.5 seconds)
   - Run with: `poetry run pytest tests/ -v`

2. **Mobile Tests** (`mobile_tests/`, 10 files):
   - Require connected Android device
   - Test actual device interactions
   - Slower execution, integration-level
   - Run with: `make test`

3. **Demo Tests** (`demo_tests/`, 6 files):
   - Example test cases showing usage patterns
   - Require device connection

### Configuration

Test configuration in `conftest.py` files handles device setup and fixtures.

Coverage configuration in `.coveragerc` targets `uiautomator2/**` modules.

## Build System

### Poetry Configuration (`pyproject.toml`)

- Python 3.8+ required
- Dependencies: `requests`, `lxml`, `adbutils`, `Pillow`, `retry2`
- Dev dependencies: `pytest`, `pytest-cov`, `isort`, `coverage`
- Entry point: `uiautomator2 = "uiautomator2.__main__:main"`

### Dynamic Versioning

Uses `poetry-dynamic-versioning` plugin:
- Version extracted from git tags
- Pattern: `^((?P<epoch>\\d+)!)?(?P<base>\\d+(\\.\\d+)*)`
- Substituted into `version.py`

### Makefile Targets

- `format`: Run isort with project-specific settings
- `test`: Run mobile tests requiring device
- `cov`: Run unit tests with coverage reporting
- `build`: Full build with asset sync and dynamic versioning
- `sync`: Download latest Android assets
- `init`: Setup ApiDemos test app

## Common Patterns

### Device Connection

```python
import uiautomator2 as u2

# Auto-detect single device
d = u2.connect()

# Connect by serial number
d = u2.connect('DEVICE_SERIAL')

# Connect via adbutils
import adbutils
dev = adbutils.device(serial='DEVICE_SERIAL')
d = u2.connect(dev)
```

### Element Operations

```python
# Native selector
d(text="Settings").click()
d(resourceId="com.android.settings:id/title").get_text()

# XPath selector
d.xpath('//*[@text="Settings"]').click()
d.xpath('@com.android.settings:id/title').get_text()
```

### Session Management

```python
# App lifecycle management
sess = d.session("com.example.app")
sess.running()  # Check if running
sess.close()    # Stop app

# Auto-cleanup with context manager
with d.session("com.example.app") as sess:
    # Interact with app
    pass  # App stopped on exit
```

### Watch Context for Popups

```python
with d.watch_context() as ctx:
    ctx.when("Accept").click()
    ctx.when("Cancel").when("Confirm").click()
    ctx.wait_stable()  # Wait for UI to stabilize

    # Your test code here
```

## Important Notes

- **Device Required**: Most functionality requires an Android device connected via ADB
- **Asset Download**: First build requires internet to download Android binaries
- **UiAutomator Version**: This is UiAutomator 2.0 (APK-based), not 1.x (JAR-based)
- **Thread Safety**: Watch context uses threading; be careful with concurrent operations
- **Timeout Settings**: Default wait timeout is 20s, configurable via `d.settings['wait_timeout']`

## Dependent Projects

- **android-uiautomator-server**: Java server running on Android device
  - Repository: https://github.com/openatx/android-uiautomator-server/
- **adbutils**: Python ADB client library
  - Repository: https://github.com/openatx/adbutils
- **uibox/**: Go-based Android binary tools (separate component in this repo)

## CLI Commands

The package provides a CLI interface via `python -m uiautomator2` or `uiautomator2`:

- `version`: Show library version
- `screenshot <file>`: Capture device screenshot
- `current`: Get current package and activity
- `install <apk>`: Install APK to device
- `uninstall <pkg>`: Uninstall package
- `start <pkg>`: Start application
- `stop <pkg>`: Stop application
- `clear <pkg>`: Clear app data
- `console`: Open interactive Python shell with device connected
- `doctor`: Check uiautomator2 environment

Use `--serial` flag to specify device when multiple are connected.
