# Preview 2 hardware checks

## Automated validation

The full image was mounted in ARM64 emulation. The installed Lite 0.1.1 application imported the bundled Quartermaster 1.5.2 core as a regular user. The package audit, SSH public-key configuration, installed-file manifest, and read-only ext4 and FAT checks passed. The compressed image extracted to a file with the same SHA-256 as the tested image. Targeted ARM64 functional tests cover rendering, controls, low-battery handling and desktop installation. A native HackberryPi boot, real device reception, and screen and input alignment remain untested.

## HackberryPi CM5 Lite

- [ ] Confirm the image boots directly into Lite and the Q20 switch routes the keyboard and trackpad to the CM5.
- [ ] Check all four corners, the header, bottom row and each Home shortcut for clipping.
- [ ] Tap a tile and **Back**. Test arrows, Enter, Esc, text entry and trackpad movement and click.
- [ ] Preview an alert tone at each configured volume through the device speaker.
- [ ] Confirm the battery reading and charging state; test the save and stop behavior near 5% with a disposable drive.
- [ ] Confirm a valid GPS fix is required to begin a drive, then test Wi-Fi and Bluetooth counts, saved logs, GPS loss and recovery, and a sustained drive.
- [ ] Open and close Terminal and Chromium; verify the Lite interface still responds.
- [ ] Test public-key SSH and shutdown after changing the local pi password.

## uConsole desktop package

- [ ] Confirm the existing desktop still works and the app opens from its icon.
- [ ] Check the full 720-pixel window height, keyboard, trackball, touch if fitted, and returning to the desktop.
- [ ] Check speaker, battery, GPS, radios, saved logs and drive recovery with the actual attached devices.
- [ ] Reinstall the package and confirm saved Lite settings and drive data remain.

Report device model, OS and exact steps on [project issues](https://github.com/valleytechsolutions/quartermaster-lite/issues). Remove location, device identifiers and credentials from logs and screenshots.
