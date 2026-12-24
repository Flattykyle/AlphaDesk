# Changelog

## 0.2.0

Make a grid without writing code: the new Builder writes it from choices you make in lists, from a pasted list of expressions, or (for SuperAlphas) from ticks. A new Ideas page gives starting ideas in plain words and shows which data you have not used yet. AlphaDesk now warns when a row is a near copy of one you already ran, and when the same formula has been tested in several grids.

- File: `AlphaDesk-Setup-0.2.0.exe`, 27,174,924 bytes (25.9 MB)
- SHA-256: `145e6893d0ef2beb77138e6e3df19b08b5ab2a3de231b17ec8fea1ef35bbc37b`
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0 or 0.1.1: quit AlphaDesk from the tray first. Your data and settings are kept. This version adds one column to the database; before it does, AlphaDesk saves a copy of the database in the `backups` folder inside the data folder.

- Builder: make a grid without writing code. Write what you expect and why, choose a recipe, choose fields from the field lists you have already loaded, and tick a few variations. AlphaDesk shows every row, the checks it can run on your PC, and the code, then saves it as an ordinary grid. A Builder grid has at most 12 rows. Saving runs nothing.
- Paste a list: paste expressions, one a line. Each line is checked and the list becomes a grid.
- SuperAlpha Builder: choose which alphas to select and how to combine them by ticking. At most 6 rows.
- Ideas page: about thirty starting ideas in plain words, grouped by kind of data. Each says why it might hold, what kind of field to look for, which Builder recipes test it, and what to be careful about. There are no field names and no ready-made expressions. "Find data" opens Datasets on that kind of data. "Build a grid" opens the Builder with the idea filled in, and the Builder asks you to add your own reason in your own words before you can go on.
- Data you have not used: from your own submitted alphas and the dataset and field lists you have loaded, AlphaDesk shows which categories you use most and which datasets you have never used. Datasets has a "never used by me" tick. This is worked out on your PC; nothing is sent anywhere. An alpha it cannot read is listed as "not read", never guessed.
- Warnings for near copies: when a row is the same formula as one you already ran or submitted, with other numbers, AlphaDesk says "Close variation of a row you ran on" with the date and a link.
- Warnings for repeated testing: when the same formula has been tested in two grids or more, AlphaDesk says that a better result now is more likely luck than signal.
- A grid you write by hand can still be any size; above 12 rows the Grids page adds a note.
- These are warnings, never blocks. Each has its own switch in Settings, on to begin with.

## 0.1.1

Settings has its own item in the menu and in the tray menu. If BRAIN rejects your email or password, AlphaDesk now says so plainly, lets you re-enter them, and no longer re-sends rejected details. The session box stays visible on small windows.

- File: `AlphaDesk-Setup-0.1.1.exe`, 27,107,823 bytes (25.9 MB)
- SHA-256: `58d1dd718ba47a8fbeff09d7a6c13d1ea5b7ca133f590c394febc23d868cb987`
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0: quit AlphaDesk from the tray first. Your data and settings are kept.

## 0.1.0

First release.

- File: `AlphaDesk-Setup-0.1.0.exe`, 27,109,916 bytes (25.9 MB)
- SHA-256: `36de7c6efe233c6032b4aa9d174a24398b8bc82272929c21eff89cc7a0bc009d`
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.

- Grids: write a grid of alphas, check it against your own field lists and settings before anything is sent, and simulate it within your quota.
- Results: one table with BRAIN's checks, correlation, and Power Pool operator and field counts; copy or download as CSV.
- SuperAlpha runs, a correlation view, an audit view, datasets and field lists from your own account.
- Dashboard with your daily limits, Genius progress and competitions.
- Runs in its own window with a tray icon; closing the window keeps simulations running.
- Back and Forward between the pages you have been on (buttons, Alt+Left / Alt+Right, the mouse's back and forward buttons).
- Your BRAIN sign-in details are kept in Windows Credential Manager. AlphaDesk never submits alphas and never signs in by itself.
- Settings: time zone and reset time, limits, goals, house rules, updates, privacy (open in the browser instead of the app window).
- Installer for Windows 10 and 11, per user, no administrator rights.
- Licensed under the AlphaDesk End-User License Agreement (see LICENSE). Everything in this version is free and needs no license file.
