# Development

## Reproduce Preview 2

The [Preview 2 release](https://github.com/valleytechsolutions/quartermaster-lite/releases/tag/v0.1.1-cm5-preview.2) points to the tested Lite source and pins Quartermaster 1.5.2. Clone with submodules to obtain the full runtime and tests. The desktop ZIP includes the runtime and installer for users.

```sh
git clone --recurse-submodules --branch v0.1.1-cm5-preview.2 https://github.com/valleytechsolutions/quartermaster-lite.git lite-preview-2
cd lite-preview-2
python3 -m qmlite --version
```

Run tests on a 64-bit Linux system with the dependencies in the install guide. The image and its installed files were checked in ARM64 emulation; physical handheld acceptance remains separate.

## Reproduce Preview 1

The [release tag](https://github.com/valleytechsolutions/quartermaster-lite/releases/tag/v0.1.0-cm5-preview.1) points to [Lite 11d5db1](https://github.com/valleytechsolutions/quartermaster-lite/commit/11d5db1f6c32361c3be4f4c0c9bee2cfe60b6cb7). Its submodule uses [Quartermaster 2a44f63](https://github.com/valleytechsolutions/Quartermaster/commit/2a44f632630e21610cec29007b995c222c95806d). For a normal desktop installation, follow the [HackberryPi](https://github.com/valleytechsolutions/quartermaster-lite/wiki/Install-on-HackberryPi) or [uConsole](https://github.com/valleytechsolutions/quartermaster-lite/wiki/Install-on-uConsole) guide.

Use a recursive clone for the test suite and sample tour. The UI source ZIP carries the core runtime and leaves out its development tools.

```sh
git clone --recurse-submodules --branch v0.1.0-cm5-preview.1 https://github.com/valleytechsolutions/quartermaster-lite.git lite-preview-1
cd lite-preview-1
git rev-parse HEAD
git submodule status
python3 -m qmlite --version
```

The tagged checkout is detached by design. Confirm the Lite hash begins with `11d5db1` and that the submodule hash begins with `2a44f63`. Do not update the submodule to a moving branch when reproducing Preview 1.

## Render the interface

Use Linux with the desktop dependencies from either install guide, plus Git and pytest. Run from the checkout root.

```sh
python3 tools/render_lite.py --only home,settings --theme dark --out samples/dark
python3 tools/render_lite.py --only home,settings --theme light --out samples/light
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy python3 -m pytest -q tests
```

The sample tour uses synthetic state. Keep generated samples separate from live data. Frame timing is host-dependent. Report the CPU and whether the run used emulation.

## Where to make changes

- `qmlite/render.py`, `qmlite/hidpi.py` and `qmlite/compass.py` draw the interface.
- `qmlite/display.py` and `qmlite/touch.py` own display and input behavior.
- `qmlite/__main__.py` starts and closes the application.
- `tests/test_cm5.py` covers layout and keyboard handling. `tests/test_lite.py` covers rendering, input and startup behavior.

The repository's `install.sh` is a system-wide Raspberry Pi installer. It installs packages, changes groups and configures system services. Neither desktop preview guide requires it.

Review the [hardware checklist](https://github.com/valleytechsolutions/quartermaster-lite/wiki/Hardware-checks) before describing an interface change as tested on a handheld.
