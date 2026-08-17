# Profiles

Profiles let you switch the desktop rack between complete working layouts. A profile records which modules are present, how the rack is arranged, and how each analyzer is configured.

Use separate profiles for jobs such as mixing, streaming, mastering checks, vertical overlays, or a minimal always-on-top meter.

## What a profile saves

A Prism desktop profile saves:

- module visibility and order;
- relative docked widths;
- all module-specific settings;
- which modules are detached into separate windows.

Prism also keeps local metadata for the main and detached window positions and sizes. This local geometry is associated with the profile but is deliberately omitted from exported `.prsm` files, preventing another computer's monitor coordinates from placing imported windows off-screen.

## What stays outside the profile

The following are application or machine choices rather than shareable profile content:

- active audio source and its device identifier;
- input trim and rolling-capture duration;
- theme selection;
- render frame target;
- Solid, Blurred, or Clear window background;
- close-to-tray, login, and tray behavior;
- Now Playing provider credentials and priority.

This separation lets you change analyzer layouts without unexpectedly changing capture hardware, credentials, or operating-system behavior.

## Switching profiles

Select the active profile from the profile control in Prism's toolbar or from the tray menu. Prism restores that profile's rack, analyzer settings, and detached modules.

Edits produce an unsaved-change dot next to the active profile. If a profile transition would discard edits, Prism asks you to choose:

- **Save** — update the active profile, then continue;
- **Discard** — switch without saving the edits;
- **Cancel** — remain on the current edited layout.

This protection also applies to other profile operations that would replace the working layout.

## Creating and saving

Open the profile menu and use:

- **Save as New Profile** to copy the current working rack into a new named profile;
- **Save to "_profile name_"** to update the active profile;
- **Rename "_profile name_"...** to rename the active user profile;
- **Delete "_profile name_"** to remove the active user profile.

The built-in **Default** profile cannot be renamed or deleted. Use **Save as New Profile** when you want a permanent variation of it.

Deleting a user profile removes its managed `.prsm` file and local window metadata after a **This cannot be undone** confirmation. If it was active, the current rack remains on-screen as a working setup with no active profile; save it as a new profile before loading something else if you still need it. Themes, captured WAV files, and audio-device preferences are not deleted.

## Importing and sharing `.prsm` files

Prism profile files use the `.prsm` extension. Choose **Import .prsm...** from the profile menu and select a file. Prism validates it, adds a managed copy to the profiles folder, and makes it active. If the imported file's internal profile ID matches an existing profile, Prism updates that managed profile rather than creating a duplicate, so keep a backup before reimporting a modified copy.

To find files for backup or sharing, choose **Show Profiles Folder**. The default folder is:

```text
Documents/Prism Profiles
```

An exported/current `.prsm` file contains the shareable layout and scope configuration, including detached state, but not machine-specific coordinates or secrets.

Current Prism profiles use format version 4. If an invalid or unsupported file cannot be imported, keep the original file and try opening it with the Prism release that created it before recreating or exporting the layout.

## Detached-window behavior

When switching profiles, Prism may open, close, resize, or redock modules to match the chosen layout. Each profile retains its own local bounds where the operating system allows it.

On native Wayland, applications cannot reliably request exact screen coordinates. Prism therefore restores the detached state but lets the compositor place the windows.

## Desktop and TUI profiles are separate

The Terminal UI has its own terminal-oriented layouts and settings under a `tui-profiles` data area. Desktop `.prsm` profiles do not load into the TUI, and TUI profiles do not control desktop windows.

See [Terminal UI](Terminal-UI) for its profile and command-line controls.

## Backup guidance

Back up `Documents/Prism Profiles` if your layouts are important. A profile does not contain audio, rolling-capture WAV files, provider tokens, or themes; back those up separately as needed.
