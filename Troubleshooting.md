# Troubleshooting

| Symptom | Check |
| --- | --- |
| CM5 panel stays blank | Power off and try the original card. Confirm a CM5 Lite without eMMC, the Q20 switch's internal position, and a working microSD boot slot. Report the board model and image checksum. |
| Keyboard types on the laptop instead | Disconnect the Q20 programming cable and put its left switch in the internal Pi position. No Bluetooth pairing is required. |
| On-screen keyboard appears | On a desktop installation, disable the Raspberry Pi on-screen keyboard in the desktop settings. The dedicated image starts without the desktop wizard. |
| Lite cannot start | On the image, use a local console or enrolled SSH key and inspect the Lite session log. On a desktop, run the installed shortcut from a terminal and check the output. |
| A desktop installer reports missing modules | Install the Python packages listed in [the Hackberry guide](Install-on-HackberryPi). Use the release desktop ZIP, which includes the Quartermaster core. |
| Download checksum differs | Stop before flashing. Re-download the file named in [Preview 2](https://github.com/valleytechsolutions/quartermaster-lite/releases/tag/v0.1.1-cm5-preview.2) and compare it with that release's SHA256SUMS.txt. |
| uConsole footer is clipped | The window needs 720 usable pixels vertically. Auto-hide the desktop panel and keep the board's display settings. Esc and Back still return to the previous screen. |
| No drive begins | Confirm a valid GPS fix. Check the GPS input and antenna, then inspect Hardware. Lite retains Quartermaster's GPS fix gate. |
| Battery is missing | Check the board's fuel gauge and its OS support. Battery reporting on each physical board still needs acceptance. |
| No SSH password login | This is expected. Add an OpenSSH public key as quartermaster.pub on the boot partition; see [the Hackberry guide](Install-on-HackberryPi). The local pi password is for the physical console. |

Include exact steps and the board model in a [project issue](https://github.com/valleytechsolutions/quartermaster-lite/issues). Remove private locations, identifiers and credentials before sharing logs.
