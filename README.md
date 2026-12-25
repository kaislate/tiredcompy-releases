<div align="center">

# TiredCompy

**Your monitor should turn off when you walk away. TiredCompy makes sure it does.**

A tiny Windows 11 tray app that shows you *which app* is keeping your screen or PC awake,
and turns the monitor off, starts the screensaver, or sleeps the PC anyway.

**[Download the latest release](https://github.com/kaislate/tiredcompy-releases/releases/latest)** · free · one file, about 7 MB

<br>

<img src="media/hero.png" alt="TiredCompy: a blocked display with countdown dials, the override chooser, and the all-clear view" width="100%">

</div>

---

This repository hosts the public downloads. The source isn't here.

## Install

1. Download `tiredcompy.exe` from the
   [latest release](https://github.com/kaislate/tiredcompy-releases/releases/latest) and put it wherever you like.
2. Run it and accept the admin prompt **once**. Windows only says *which app* is keeping the PC
   awake to a program with administrator rights.
3. With *Start at login* on (the default), later logins start it silently.

The exe isn't code-signed, so Windows SmartScreen may warn on the first run: **More info → Run anyway**.
To check your download first, compare its hash with the `.sha256` file on the release page:

```powershell
Get-FileHash .\tiredcompy.exe -Algorithm SHA256
```

## What it does

| | |
|---|---|
| **Monitor off, for real** | Once you've been idle past your Windows monitor timeout (plus a short grace period), the monitor is turned off even if an app is blocking it. |
| **Audio never keeps the screen on** | Keep listening to a stream or music. The monitor still turns off; the audio keeps playing. |
| **Careful about sleep** | The PC is only forced to sleep when nothing is playing, no never-sleep app (Ableton by default) is running, and Windows isn't busy with its own work. |
| **See who's doing it** | Every app, driver and service holding a power request, and the kinds of request it holds. |
| **Keep awake on demand** | Keep the PC awake for 1 h, 2 h, or until you cancel. One click in the window or the tray menu. |
| **Lightweight** | Single exe, no runtime. The tray agent uses about 2 MB of RAM. |
| **Private** | No network access, no telemetry. Settings live in one local JSON file. |

<table>
<tr>
<td width="38%"><img src="media/blocked.png" alt="Main window: Brave blocking the display, sleep held by Ableton"></td>
<td width="62%"><img src="media/settings.png" alt="Settings next to the main window"></td>
</tr>
</table>

<sub>The screenshots show made-up data.</sub>

## Uninstall

1. Open settings and turn off **Start at login**.
2. Remove any overrides you added, with their **Remove** buttons.
3. Quit from the tray menu, delete the exe, and delete `%APPDATA%\TiredCompy`.

## Problems and ideas

[Open an issue](https://github.com/kaislate/tiredcompy-releases/issues).

## License

Free to download and use, at home or at work. TiredCompy is proprietary software:
© 2026 The TiredCompy contributors, all rights reserved. See [LICENSE](LICENSE).
It includes open-source components under their own licences, listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
