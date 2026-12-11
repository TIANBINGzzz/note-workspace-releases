# Note Workspace

Note Workspace provides a shared account for desktop notes, to-dos, reminders, and a desktop pet.

## Windows

Download the [latest Windows release](https://github.com/TIANBINGzzz/note-workspace-releases/releases/latest) and choose the installer ending in x64-setup.exe.

If you use version 2.x, quit the tray app and install version 1.0.0 once. After that, use the pet’s **Check for updates** menu or turn on automatic updates in **Settings → Client**.

## macOS on Apple silicon

Download the DMG ending in `-aarch64.dmg`, open it, and drag Note Workspace into Applications. [Latest release](https://github.com/TIANBINGzzz/note-workspace-releases/releases/latest)

The Mac download is distributed without Apple Developer ID signing or notarization. If macOS blocks the first launch, try opening the installed app once, then choose **Open Anyway** in **System Settings → Privacy & Security**. To receive future signed updates, enable **Settings → Client → Automatic updates**. You can also choose **Check for updates** from the pet menu.

## UOS V20 Professional 1060 amd64

Both UOS packages use the same frontend and desktop behavior. The rendering engine differs by package.

| Package | Download size | Runtime |
| --- | ---: | --- |
| [Lightweight · system WebKitGTK 4.0](https://github.com/TIANBINGzzz/note-workspace-releases/releases/download/v1.0.5-uos.1/Note-Workspace-1.0.5-uos.1-amd64-system-webkit4.0.deb) | 3,210,396 bytes | Uses system WebKitGTK 2.38.5 or newer |
| [Bundled · WebKitGTK 4.1](https://github.com/TIANBINGzzz/note-workspace-releases/releases/download/v1.0.5-uos.1/Note-Workspace-1.0.5-uos.1-amd64-bundled-webkit4.1.deb) | 131,746,976 bytes | Includes WebKitGTK 2.50.6 |

The bundled package is 128,536,580 bytes larger. Install either .deb from the file manager, or use sudo apt install ./package-name.deb from its download directory. To switch packages, quit Note Workspace from the tray before installing the other one.

## UI and motion comparison

The paired UOS 1060 test covered 10 common interactions and observed 12 pet poses in each package. The [window comparison](https://github.com/TIANBINGzzz/note-workspace-releases/releases/download/v1.0.5-uos.1/uos-controls-comparison.png) and [20-frame pet motion comparison](https://github.com/TIANBINGzzz/note-workspace-releases/download/v1.0.5-uos.1/uos-pet-motion.gif) show the measured output.

The interfaces share their layout and animation logic, while pixel output varies with WebKitGTK and system font rendering. The measured screenshot differences were 1.92% for the workbench, 2.27% for the sticky note, 2.74% for the pet, 4.00% for its menu, and 10.88% for appearance settings. WebKitGTK 4.0 in the UOS image did not support CSS oklch, while 4.1 did.

The final lightweight package's reminder flow could not be completed in the WSL2/Xvfb test runner because its X11 session exited with BadImplementation. A UOS V20 1060 virtual machine also blocked unsigned packages under its signed-app-only policy. The lightweight reminder flow therefore remains unverified on the native UOS kernel.

Neither package carries a UOS application signature. A device configured to allow only signed applications may block installation or launch. Use an administrator-approved installation channel on managed devices.

[UOS release and downloads](https://github.com/TIANBINGzzz/note-workspace-releases/releases/tag/v1.0.5-uos.1) · [Open Note Workspace](https://notes.patrickhome.top)

