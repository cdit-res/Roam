# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is Roam

Roam is a field data collection application built on top of QGIS libraries and Python/PyQt5. It targets Windows tablet devices. The repo contains two runnable applications:

- **Roam** (`src/roam/`) — the field app used by data collectors
- **Config Manager** (`src/configmanager/`) — a desktop tool for configuring Roam projects

QGIS must be installed on the development machine. The final distributable is a fully self-contained Windows exe (cx_Freeze) that does **not** require QGIS on client machines.

## Development Setup

QGIS 3.x (OSGeo4W) must be installed. On Linux, set:

```bash
export QGIS_PREFIX_PATH=/usr
export PYTHONPATH=${QGIS_PREFIX_PATH}/share/qgis/python/:${QGIS_PREFIX_PATH}/share/qgis/python/plugins:$(pwd)/src
```

On Windows, use `.\scripts\editors\pycharm-pyqgis.bat` to open PyCharm with the correct environment.

## Commands

### Build UI files (required after editing any `.ui` or `.ts` file)

```bash
# Linux
python setup.py build_qt

# Windows
build.bat build
```

UI files (`.ui`) are compiled to `_ui*.py` files by `pyuic5`. Resource files (`.qrc`) are compiled to `*_rc.py` by `pyrcc5`. The compiled files are committed — never edit them directly.

### Run tests

```bash
# All tests (requires QGIS env setup)
py.test src/roam_tests -v

# Single test file
py.test src/roam_tests/test_form.py -v

# Single test
py.test src/roam_tests/test_form.py::test_should_return_label_from_config -v
```

`pytest.ini` is at the repo root. Tests require a live QGIS environment; `conftest.py` bootstraps QGIS via `roam.environ._setup()`.

### Run from source (Linux)

```bash
python src/roam          # Field app
python src/configmanager # Config Manager
```

### Build Windows exe / installer (Windows only)

```bash
build.bat exe       # Creates dist/Roam.exe
build.bat release   # exe + zip in release/
build.bat installer # or inno_installer
```

## Architecture

### Project / Form data model

A Roam **project** is a folder inside the `projects/` directory. Each project folder contains:
- `project.config` — YAML settings for the project (forms, layers, sync providers, plugins)
- `project.qgs` (or `.qgz`) — QGIS project file
- One subfolder per **form** (e.g. `myform/`), each with a `form.config` YAML and optional `form.ui`

`src/roam/project.py:Project` wraps a project folder. `src/roam/roam_form.py:Form` wraps a form folder. Config is loaded/saved via `src/roam/config.py` using `readfolderconfig`/`writefolderconfig` (YAML).

### Application startup flow

`src/roam/__main__.py` → `roam.environ.setup()` (context manager) → initialises `QgsApplication`, loads config, registers editor widgets, loads projects, opens `MainWindow`. The same pattern applies to `src/configmanager/__main__.py`.

`roam.environ.RoamApp` holds references to paths (profileroot, projectsroot, settingspath) and the `QgsApplication` instance.

### Event bus

`src/roam/api/events.py:RoamEvents` is a module-level singleton `QObject`. Components communicate by emitting and connecting to its signals (e.g. `RoamEvents.openfeatureform`, `RoamEvents.projectloaded`, `RoamEvents.onShowMessage`). Import it as `from roam.api import RoamEvents`.

### Editor widgets

Custom field widgets inherit from `EditorWidget` (`src/roam/editorwidgets/core/editorwidgetbase.py`) or `LargeEditorWidget`. Each widget class declares a `widgettype` string attribute. All built-in widgets are registered in `registerallwidgets()` (`src/roam/editorwidgets/core/__init__.py`). To add a new widget type: subclass `EditorWidget`, set `widgettype`, and add it to `registerallwidgets()`.

The Config Manager has its own parallel set of editor widget wrappers in `src/configmanager/editorwidgets/` for editing widget configuration.

### UI files

Every window/dialog uses a Qt Designer `.ui` file in a `ui/` subfolder. Compiled Python modules are imported via `src/roam/ui/uifiles.py`, which maps logical names to `(widget_class, base_class)` pairs used with multiple-inheritance. Pattern:

```python
class MyDialog(my_widget, my_base):
    def __init__(self):
        super().__init__()
        self.setupUi(self)
```

### Plugin system

Plugins are Python packages whose name ends with `_plugin`. They are discovered by `roam.api.plugins.load_plugins_from()` which scans the profile's `plugins/` folder and `src/plugins/`. A plugin exposes a `pages()` function returning `Page` subclasses to add tabs to the main window, and optionally `ToolBar` subclasses. See `src/plugins/search_plugin/` for a reference implementation.

Plugins are enabled per-project via `plugins: [search_plugin]` in `project.config`.

### Syncing

Sync providers are configured per-project in `project.config` under a `providers:` key. Each provider references a script (`cmd:`) run as a `QProcess`. The built-in type is `BatchFileSync` (`src/roam/syncing/replication.py`). Environment variables `ROAM_PROJECT_ROOT`, `ROAM_PROJECT_DATA`, and `ROAM_PROJECTS_HOME` are injected into the process.

### Defaults system

Field default values are resolved in `src/roam/defaults.py`. A default can be a plain string (with `%ENV_VAR%` and `[% expression %]` expansion), or a dict with `type:` pointing to a registered default provider (e.g. GPS coordinates, layer expression).

### Config files (YAML)

| File | Purpose |
|---|---|
| `roam.config` | App-level settings (GPS port, icon mode, project paths, update server) |
| `project.config` | Per-project settings (forms, select layers, sync providers, plugins) |
| `form.config` | Per-form settings (layer, widgets, defaults, validators) |
| `configmanager.config` | Config Manager application settings |

`roam.config.settings` is a module-level dict populated at startup by `roam.config.load()`.
