# UltraRig for the M-VAVE Tank-G, Tank-B, Black Box and Tank Mini

UltraRig is an alternative firmware for the **M-VAVE Tank-G, Tank-B, Black Box and Tank Mini** multi-effects pedals ([which ones](#supported-pedals)): NAM (Neural Amp Modeler) A2-Lite
amp captures, an editable effects chain with parallel branches, cabinet IRs, 32 presets with 4 scenes each, a tuner, and a control page
on your computer (UltraRig Editor), plus optional Android and iPhone apps over Bluetooth. Out of the box the footswitches work like the factory firmware
(8 banks of 4 presets, a Live mode for the effects and the knobs), or you can give each one your own actions.

> **Status: public alpha.** Expect bugs. It works well, and it keeps getting better with every report: it's a passion project I work on in my spare time, and the community makes it better by testing it. Use it at home or on stage, at your own risk. Keep the backup the installer makes.
> UltraRig is **not affiliated with or endorsed by M-VAVE / Cuvave / Sinco or JieLi**. "M-VAVE", "Tank-G", "Tank-B", "Black Box" and "Tank Mini" are trademarks of their owners
> and are used here only to name the compatible hardware.

**Website and release news:** [ultrarig.app](https://ultrarig.app). Leave your email there to get a note when a new version is out.

## Supported pedals

As of alpha 15. The installer reads your pedal before writing anything and stops if it isn't supported.

| Pedal | Factory firmware | Status | Windows | Mac | Linux (beta) |
|---|---|---|---|---|---|
| Tank-G v2 | 97, 98, 99 | Supported | Yes | Yes | Yes |
| Tank-G v1 | 97, 98 | Supported | Yes | Yes | Yes |
| Tank-B v1 and v2 | 100 | Supported | Yes | Yes | Yes |
| Tank-B v2 | 99 | In testing | Yes | Yes | Yes |
| Black Box | 016, 017, 019, 020, 022, 023 | Supported (022 still in testing) | Yes | Yes (on 022 or 023, the first install needs Windows) | Yes (on 022 or 023, the first install needs Windows) |
| Tank Mini | 009, 011 | Supported | Yes | Yes | Yes |
| Ziron Station B | 100 | In testing | Yes | Yes | Yes |
| Ziron Station G | 101 | In testing | Yes | Yes | Yes |

**Cube Baby (guitar, bass and acoustic):** it has its own installer and editor, for Windows, Mac and Linux: [ultrarig.app/cube](https://ultrarig.app/cube).

UltraRig Editor for Mac needs macOS 13 (Ventura) or newer.

A Tank-G or Tank-B sold under another brand (Lekato, Yuimer, Playwell, NMD) is the same pedal: if the installer recognizes it, it
installs the same way.

**Not yet:**

- **Tank-G v2 on 96, 53 or older:** update it first with M-VAVE's M-UPGRADE from [m-vave.com/download](https://m-vave.com/download),
  then run the installer. That update puts the factory presets, amps and cabs back, so save your own with M-EFCS first.
- **Tank-G v1 on 99:** not supported yet.
- **Tank-B v2 on 98 or older, and Tank-B v1 on anything older than 100:** update it first with M-VAVE's M-UPGRADE, then run the installer.
- **Ziron Station B on an older version than 100, or Station G on an older version than 101:** update it first with Ziron's M-UPGRADE, then run the installer.
- **Any other pedal or version:** run the [UltraRig Check](../../releases/tag/check1) and send the report. Requests are welcome.

## Download

Every version is in [Releases](../../releases/latest). The Black Box and the Tank Mini have their own release next to each Tank one
(for example `alpha15-blackbox` and `alpha15-mini`), or pick your pedal at [ultrarig.app](https://ultrarig.app/#download). For the Tank-G and the Tank-B:

| File | For |
|---|---|
| `UltraRig-<version>-v2-win.zip` | Tank-G and Tank-B **v2**: the installer and UltraRig Editor, for Windows (`-v2-mac.dmg` for a Mac, `-v2-linux-x64.tar.gz` for Linux) |
| `UltraRig-<version>-v1-win.zip` | Tank-G and Tank-B **v1**: the same, for the v1 (`-v1-mac.dmg` for a Mac, `-v1-linux-x64.tar.gz` for Linux) |
| `UltraRig-<version>-android.apk` | Optional: the Android app |

Not sure which one you have? The installer tells you, and it refuses a package made for the other board.

## Before you install

- **A supported pedal and factory firmware:** see [Supported pedals](#supported-pedals).
- Windows 10 or 11, a Mac or Linux (beta) to install, and a USB **data** cable plugged straight into the computer (no hub).
- The installer checks your pedal before writing anything and, if it isn't supported, stops without changing anything.

## Install

1. Unzip the package for your pedal and read `README.txt` inside. Keep all its files together.
2. Connect the pedal, switch it on, close M-EFCS and M-UPGRADE, and unplug other USB MIDI or audio devices.
3. Run `UltraRig-Installer.exe` (on the v1, as administrator) and click "Install UltraRig". If Windows asks to format a disk, click
   **Cancel**: that disk is the pedal.
4. It backs up the whole pedal first, then writes UltraRig and restarts the pedal. Don't unplug or switch off the pedal until the window
   says it's installed.
5. Open UltraRig Editor, which the installer sets up, and click "Connect". Or use the phone app.

Updating from an older UltraRig is the same installer: click "Update UltraRig". Your presets, captures and IRs are kept.

**Your backup** is in `Documents\tankg_installer\backup_<date>`. It is the only way back to the factory firmware (installer: "Go back to
the factory firmware"). Copy it somewhere safe and **never share it**: it holds data unique to your unit. Error reports never include it.

## Pedal check (optional)

Want to know first whether your pedal is supported? The [UltraRig Check](../../releases/tag/check1) only reads the pedal and never writes
anything. Unzip it, read `README-CHECK.txt`, run `UltraRig-Check.exe` and, if you like, send the report file through a
[Check report issue](../../issues/new?template=check-report.yml).

## Bugs and ideas

Use "Send report to the developer…" on the control page, or [open an issue](../../issues) with the output of "Copy diagnostics".
Pedal requests are welcome too.

## License

UltraRig is free for **personal, non-commercial use** under the [PolyForm Strict License 1.0.0](LICENSE.md). You may not sell the firmware
or pedals with it installed, and you may not distribute modified versions or build new works from the installer, the firmware, the control
page or UltraRig Editor. Two things are allowed on top of that:

1. Anyone may share exact, unmodified copies of the official packages from the [releases page](../../releases), together with LICENSE.md and NOTICE.md.
2. You may modify your own copy only to diagnose or fix a problem on your own pedal, for personal use, without distributing it. Please report the fix instead.

Versions up to alpha 11 were released under the PolyForm Noncommercial License 1.0.0 and keep it. UltraRig comes **with no warranty of any
kind**; installing a non-official firmware may void your warranty. Third-party components keep their own licenses: see [NOTICE.md](NOTICE.md).
The source code is not published.
