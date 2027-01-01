# AlphaDesk

AlphaDesk is a desktop app for Windows that helps a WorldQuant BRAIN consultant organize their own research. It runs on your PC, signs in to BRAIN with your own account when you tell it to, and keeps your simulations, results and notes in one place: grids of alphas to simulate, a results table with BRAIN's checks, correlation and Power Pool counts, and a dashboard of your daily limits.

**The Builder (new in 0.2.0): make a grid without writing code.** Say what you expect and why, choose a recipe and fields from lists, and AlphaDesk writes the grid, shows you every row and the code, and saves it for you to run when you choose.
You can also paste a list of expressions, or build a SuperAlpha grid by ticking rules. The Ideas page offers starting ideas in plain words and shows which data you have not used yet.

**Field Scan (new in 0.3.0): run one template over many data fields,** in waves, and see which are worth a closer look. A luck line shows what chance alone would give, and the last back-test year stays hidden until you ask for it.

**The AI helper (new in 0.3.0, optional, off to begin with).** A page where you can chat with the AI you choose, with your own key for ChatGPT, Claude, Gemini, Mistral, DeepSeek or Llama (through Groq). Answers appear as they are written, and you choose Quick or Think harder. Buttons in Ideas and the Builder sharpen an idea, find the kind of data it needs, suggest a template, explain a term or argue against your idea. In a chat, the earlier messages of that chat are sent again with each new message. AlphaDesk hides field, dataset and alpha names before anything is sent, and shows you what is sent before it goes. Chats are kept in AlphaDesk's database on your PC, and Settings can delete them. Results and figures from BRAIN are never sent to an AI provider.

> **Windows only.** AlphaDesk runs on a PC with Windows 10 or Windows 11. It does not run on a Mac, on Linux, on a Chromebook or on a phone or tablet, and there is no version for them. If you do not have a Windows PC, do not download it: the installer will not open.

> **Independent tool. Not affiliated with or endorsed by WorldQuant. You are responsible for following BRAIN's terms of use.**

## What AlphaDesk does not do

- **It never submits alphas.** There is no submit button and no submit code. You submit on the BRAIN website yourself.
- **It never signs in by itself.** It signs in to BRAIN only when you press "Log in".
- **The only thing it can change on your BRAIN account is Osmosis points,** and only when you switch that on in Settings and confirm each list of changes. It is off to begin with.
- **It says what it contacts.** AlphaDesk's own code contacts the BRAIN API and one small file in this repository to see whether a newer version exists. If you switch on the AI helper, it also sends what you type, with the names of fields, datasets and alphas hidden, to the AI provider you choose; in a chat, the earlier messages of that chat go again with each new message. It is off to begin with. The version check sends no information about you and can be switched off in Settings. Your results, your sign-in details and your BRAIN account data stay on your PC: they are not sent to the publisher or to an AI provider.
- **It runs only on your PC.** The app listens on `127.0.0.1` and cannot be reached from another computer.

Your BRAIN email, password and session are kept in Windows Credential Manager, never in a file. An AI key, if you save one, is kept there too.

## Privacy note about the app window

AlphaDesk opens in its own window. That window is drawn by WebView2, a part of Windows made by Microsoft. Like Microsoft Edge, WebView2 may contact Microsoft on its own. AlphaDesk sends nothing through it and cannot see or control that connection.

If you prefer, open **Settings → Privacy** and switch on **"Open AlphaDesk in my browser instead of the app window"**. From the next start AlphaDesk opens in your default browser and WebView2 is not started at all.

## Requirements

- A PC with Windows 10 or Windows 11, 64-bit, with current Windows updates. Nothing else: not a Mac, not Linux, not a Chromebook, not a phone or tablet.
- A WorldQuant BRAIN consultant account.
- About 100 MB of disk space. No administrator rights are needed.

If the app window cannot open on your PC, AlphaDesk tells you so and opens in your browser instead.

## Current version

| | |
|---|---|
| Version | 0.3.0 |
| File | `AlphaDesk-Setup-0.3.0.exe` |
| Size | 27,680,907 bytes (26.4 MB) |
| SHA-256 | `d577cd6c4d07910e82213ed10fa802c322ae6cf43bb4bf2f1566a2961a04bc76` |

The installer is **not code-signed**. Windows SmartScreen will warn about it; the steps below show how to check the file and proceed.

## Install

**Before you download: AlphaDesk is for Windows only.** The file is a Windows installer (`.exe`). It does not run on a Mac, on Linux, on a Chromebook or on a phone.

1. Open the [latest release](https://github.com/Flattykyle/AlphaDesk/releases/latest) and download `AlphaDesk-Setup-<version>.exe` and `AlphaDesk-Setup-<version>.exe.sha256`.
2. Check the download (recommended). In PowerShell, in the folder with the two files:

   ```powershell
   (Get-FileHash .\AlphaDesk-Setup-0.3.0.exe -Algorithm SHA256).Hash.ToLower()
   Get-Content .\AlphaDesk-Setup-0.3.0.exe.sha256
   ```

   The long string of letters and digits printed by the first line must be the same as the one at the start of the second, and for version 0.3.0 both must be:

   ```
   d577cd6c4d07910e82213ed10fa802c322ae6cf43bb4bf2f1566a2961a04bc76
   ```

   If they differ, delete the file and download it again. Do not run it.
3. Run the installer. The installer is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**. Only do this after the check in step 2 matched.
4. Follow the installer. It installs for your Windows account only and adds a Start Menu shortcut.
5. Start AlphaDesk. The first start walks you through four short screens: the notice, a password for AlphaDesk itself, your BRAIN sign-in details, and your time zone.

Closing the window keeps AlphaDesk running in the system tray so simulations continue. To stop it, right-click the tray icon and choose **Quit**, or use **Quit AlphaDesk** at the bottom of the sidebar.

## Update

AlphaDesk never downloads or installs anything by itself. When a newer version exists, a banner appears with a link to this page.

1. Quit AlphaDesk (tray icon → Quit).
2. Download the new installer from the [latest release](https://github.com/Flattykyle/AlphaDesk/releases/latest), check it as above, and run it.

Your data and settings are kept. Before a new version changes the database, AlphaDesk saves a copy of it in the `backups` folder inside the data folder.

## Uninstall

Use **Settings → Apps → Installed apps → AlphaDesk → Uninstall** in Windows. Quit AlphaDesk first.

The uninstaller removes the program folder and the shortcuts, and asks two questions:

- **Your BRAIN sign-in details and any AI keys in Windows Credential Manager:** removed unless you choose to keep them.
- **Your data folder (database, grids, settings, logs):** kept unless you choose to remove it.

## Where your data lives

- Program: `%LOCALAPPDATA%\Programs\AlphaDesk`
- Data (database, grids, settings, logs, backups): `%LOCALAPPDATA%\AlphaDeskApp`. Settings shows the exact path.
- Sign-in details and AI keys: Windows Credential Manager, under names beginning with `AlphaDeskApp`.

To move to another PC, copy the data folder. Sign-in details and AI keys are not in it and must be entered again.

## Report a problem

Open an issue here: [Issues](https://github.com/Flattykyle/AlphaDesk/issues).

**Issues are public. Never post any of the following in an issue:**

- your BRAIN email, password, session, an AI key or any other credentials;
- alpha expressions, field names from your research, or results;
- your BRAIN user id or any other account data;
- the AlphaDesk database or settings file.

Say what you did, what you expected and what happened, and include the AlphaDesk version (bottom of the sidebar) and your Windows version. If a log is needed you will be asked for the relevant lines; read them before you paste them.

## License

Copyright (c) 2026 Frankline Omollo. All rights reserved.

AlphaDesk is licensed, not sold, under the AlphaDesk End-User License Agreement in [LICENSE](LICENSE). The installer shows the same text before it installs, and the app shows it under **Settings → About**. In short: you may install and use it for your own research; you may not sell, redistribute or modify it; it comes with no warranty. The agreement is governed by the laws of Kenya.

The licenses of the third-party components shipped with AlphaDesk are in the file `THIRD_PARTY_NOTICES` in the program folder.

## Contact

Problems with the app: [Issues](https://github.com/Flattykyle/AlphaDesk/issues) (public: read the warning above first). Anything else, including licensing: smithersfrank5@gmail.com.
