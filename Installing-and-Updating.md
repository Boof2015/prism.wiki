# Installing and Updating

Prism releases provide several package types because the desktop app, DAW plugins, and terminal interface have different installation requirements. Choose a normal installer when you want the complete product with the least manual setup.

## Downloads by platform

| Platform | Packages | Desktop app | DAW plugins | `prism-tui` |
| --- | --- | --- | --- | --- |
| macOS | PKG; ZIP for manual installation | Yes | PKG installs VST3, AU, and CLAP; ZIP requires manual placement | PKG links it into `/usr/local/bin`; ZIP is manual |
| Windows | Installer; portable executable | Yes | Installer offers separate VST3 and CLAP options; portable does not perform plugin installation | Installer adds Prism's TUI resource directory to machine `PATH`; portable does not |
| Linux | AppImage, DEB, RPM, `tar.gz` | Yes | DEB/RPM install VST3 and CLAP; `tar.gz` includes helpers for both; AppImage does not include installable plugins | DEB/RPM link it into `/usr/bin`; `tar.gz` is manual; AppImage does not include it |

Always read the release notes for a specific build. Packaging details can change independently of Prism's visible feature set.

## macOS

The PKG installs Prism in `/Applications`, installs eight analyzers plus Bridge in VST3, AU, and CLAP formats in the normal system locations, and makes `prism-tui` available from the shell through `/usr/local/bin`.

System-output capture uses CoreAudio process taps and requires macOS 14.2 or newer. The first capture may trigger a macOS privacy prompt. If capture remains unavailable after approval, quit and reopen Prism so the operating system can apply the permission.

## Windows

The normal installer installs the desktop app and TUI path entry. Its separate VST3 and CLAP options are selected by default; each installs eight analyzers plus Bridge. Choose formats your DAW supports.

Prism's analyzer plugins use Microsoft Edge WebView2 for their interface. Current Windows 10 and Windows 11 installations normally include it. If an analyzer plugin reports that WebView2 is unavailable, repair or install the Evergreen Runtime. Bridge's native nameplate does not require it.

**Blurred** window backgrounds require Windows 11 build 22621 or newer. **Solid** and **Clear** remain available when blurred acrylic is unsupported.

## Linux

Prism captures system output through PulseAudio monitor sources. PipeWire installations normally work when their PulseAudio compatibility service is active.

- DEB and RPM packages install the desktop app, eight analyzers plus Bridge under `/usr/lib/vst3` and `/usr/lib/clap`, and a `prism-tui` link under `/usr/bin`.
- The `tar.gz` package includes `resources/plugins/install-vst3.sh` and `resources/plugins/install-clap.sh`. Their defaults are `$HOME/.vst3` and `$HOME/.clap`; `--system` selects `/usr/lib/vst3` and `/usr/lib/clap`. See [DAW Plugins](DAW-Plugins#linux) for the commands.
- AppImage is a portable desktop-only package. It carries neither installable DAW plugin resources nor `prism-tui`.

Native Wayland does not let Prism programmatically move windows to the top or bottom, and Prism does not persist exact window geometry there. X11 and XWayland do not have those two restrictions.

Analyzer editors need compatible WebKitGTK inside the DAW's environment, including inside a Flatpak runtime when applicable. See [DAW Plugins](DAW-Plugins#blank-or-unavailable-interface).

On **Hyprland with native Wayland**, settings may not appear until the window is moved. Testers work around this by launching Prism through XWayland with `--ozone-platform=x11`. See [Settings do not appear until the window is moved on Hyprland](Troubleshooting#settings-do-not-appear-until-the-window-is-moved-on-hyprland) for where to put the option.

## Updating Prism

Prism checks GitHub Releases when it opens. When a newer version is available, the version block in the toolbar gains an update indicator; select it to open the release page.

Updating the app does not intentionally remove your documents:

- profiles remain in your **Prism Profiles** folder;
- themes remain in **Prism Themes**;
- exported clips remain in **Prism Captures**;
- local preferences, window state, provider priority, and securely stored secrets remain in the platform application-data area.

Back up custom `.prsm` and `.iro` files before replacing or manually cleaning application-data folders.

## Verifying an installation

After installing:

1. Open Prism and confirm **Audio Source** reaches **Capturing**.
2. Check that the toolbar displays the expected version.
3. Run `prism-tui --version` in a new terminal if the package should have installed the TUI.
4. Rescan plugins in the DAW and look for the eight analyzers and **Prism Bridge** in each installed format.

If only one part is missing, use [DAW Plugins](DAW-Plugins), [Terminal UI](Terminal-UI), or [Troubleshooting](Troubleshooting) before reinstalling everything.
