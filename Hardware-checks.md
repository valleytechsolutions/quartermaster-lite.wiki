## Preview 1 verification

| Check | Evidence |
| --- | --- |
| Release downloads | The compressed image, UI source ZIP and checksum file were downloaded publicly and matched the expected sizes and SHA-256 values. |
| Image integrity | The extracted image matched its separate checksum. FAT and ext4 passed read-only checks. The installed files and permissions matched the image manifest. |
| App startup | An ARM64 virtual machine mounted the image read-only. The desktop command ran with the image's own Python and SDL libraries, reached an idle 720 × 720 Home screen as a regular user and exited. |
| Desktop guides | Both guides reached Home and exited in the same ARM64 environment using separate temporary home directories, the verified ZIP and SDL's dummy display. The ZIP was supplied locally. Package installation, desktop window placement and real controls still need device checks. |
| Display | The renderer produced 89 sample frames at 720 × 720. The [gallery](https://github.com/valleytechsolutions/quartermaster-lite/wiki/Gallery) shows selected examples. |
| Physical handhelds | **Pending.** Software checks cannot verify a physical boot, LCD alignment, keyboard, touch, trackball, battery, audio or peripherals. |

## HackberryPi CM5 checklist

- [ ] Boot through setup and reach the desktop. On the image, confirm Lite appears once after login.
- [ ] Check the first and last pixel columns, top status line and bottom row for clipping.
- [ ] Tap each corner tile and confirm that the correct tile opens exactly once.
- [ ] Move between the two Home rows with both the keyboard and trackpad. Check that the column is preserved.
- [ ] Verify speaker output and compare the battery reading with the operating system where possible.
- [ ] Quit, confirm keyboard control returns to the desktop, then reopen the app.

## uConsole CM4 checklist

- [ ] Confirm your usual desktop, display rotation and input devices still work.
- [ ] Check the complete 720-pixel height, including the last footer row. Note any panel or title bar overlap.
- [ ] Use the trackball to click an item. Confirm the keyboard moves the selection once per keypress.
- [ ] Switch to another window. Confirm Lite receives keys only when focused.
- [ ] Quit and reopen from the same launcher. Verify the existing desktop and original profile remain available.

[Report your results](https://github.com/valleytechsolutions/quartermaster-lite/issues) with the device model, OS and installation route. Omit identifying data and use a cropped screenshot if needed.
