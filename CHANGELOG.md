# Changelog

## 0.3.0

Field Scan runs one template over many data fields, in waves, and shows which are worth a closer look. In the Template Lab and the Builder you tick settings instead of typing them, and test several of them in one grid. Results can be grouped by setting. An optional AI helper, off to begin with, is a page where you can chat with the AI you choose, with your own key. The license changed: section 5 covers the AI helper.

- File: `AlphaDesk-Setup-0.3.0.exe`, 27,680,907 bytes (26.4 MB)
- SHA-256: `d577cd6c4d07910e82213ed10fa802c322ae6cf43bb4bf2f1566a2961a04bc76`
- For Windows computers only. Mac, Linux, Chromebook and phones are not supported yet.
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1, 0.2.0, 0.2.1, 0.2.2, 0.2.3, 0.2.4 or 0.2.5: quit AlphaDesk from the tray first. Your data, your settings, your AlphaDesk password and your saved BRAIN sign-in are kept. AlphaDesk adds to the database, and first saves a copy of it in the `backups` folder inside the data folder. Over 0.2.5 nothing you stored is changed: it only adds empty tables for Field Scan and for AI chats.
- On the first start after the update a note says once that the license changed, with a link to the text.

- Field Scan: run one template over many data fields, in waves, and see which are worth a closer look. A luck line shows what chance alone would give, and the last back-test year stays hidden until you ask for it.
- Template Lab and Builder: tick settings instead of typing them, and test several neutralizations, decays, truncations and maxTrade in one grid. The Sweep tab is now a tick box in "Build a grid".
- Results: group by setting.
- AI helper (optional, off to begin with): a page where you can chat with the AI you choose, with your own key for ChatGPT, Claude, Gemini, Mistral, DeepSeek or Llama (through Groq); answers appear as they are written; choose Quick or Think harder. In a chat, the earlier messages of that chat are sent again with each new message. Buttons in Ideas and the Builder sharpen an idea, find the kind of data it needs, suggest a template, explain a term or argue against your idea. AlphaDesk hides field, dataset and alpha names before anything is sent, and shows you what is sent before it goes. Chats are kept in AlphaDesk's database on your PC, and Settings can delete them.
- Long template names no longer overlap.
- One warning per field, not per row, when a normal field is inside a vector operator.
- The license changed: section 5 covers the AI helper.
- AlphaDesk still never submits alphas, and Osmosis points remain the only thing it can change on your BRAIN account, only when you switch that on and confirm.

## 0.2.5

In the Builder you can use your own templates: type one with $slots, or paste an expression and turn it into a template. You can write your own SuperAlpha selections and combos and test every pairing in one grid. Datasets can send fields straight into your own templates. A note tells you when a row mixes datasets. In Results, a theme that does not match is no longer counted as a failed check, and values below BRAIN's limit are marked.

- File: `AlphaDesk-Setup-0.2.5.exe`, 27,476,837 bytes (26.2 MB)
- SHA-256: `2074c3d79d510acb6ca42cf887186b0496f2b8d20e69f9301091c3bbe9592056`
- For Windows computers only. Mac, Linux, Chromebook and phones are not supported yet.
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1, 0.2.0, 0.2.1, 0.2.2, 0.2.3 or 0.2.4: quit AlphaDesk from the tray first. Your data, your settings, your AlphaDesk password and your saved BRAIN sign-in are kept. Over 0.2.4 the database is not changed. Over an older version AlphaDesk adds to the database, and first saves a copy of it in the `backups` folder inside the data folder.

- Builder: use your own templates. Type one with $slots, or paste an expression and turn it into a template.
- Builder: write your own SuperAlpha selections and combos, and test every pairing in one grid.
- Datasets can send fields straight into your own templates.
- A note tells you when a row mixes datasets.
- Results: a theme that does not match is no longer counted as a failed check, and values below BRAIN's limit are marked.
- Fixed: the SuperAlpha tab ignored the choice of Selection handling in earlier versions. If you built a SuperAlpha grid there with Non-Zero or Non-NaN, build it again.
- Fixed: an old draft that cannot be read no longer leaves a page blank.
- AlphaDesk still never submits alphas, and Osmosis points remain the only thing it can change on your BRAIN account, only when you switch that on and confirm.

## 0.2.4

Datasets, field lists and the Builder have an Underutilized filter, and the field CSV has an underutilized column. Copy, Download and Send use only the rows you see, or the ticked ones among them. Star an alpha to keep it in Favorites. Delete grids you no longer need and restore them for 30 days. For vector fields you see the final expression before the run. Results show the theme names from BRAIN's own check. The Osmosis lock time is shown in US Eastern time first.

- File: `AlphaDesk-Setup-0.2.4.exe`, 27,431,463 bytes (26.2 MB)
- SHA-256: `99e734ff95100f4554d4a216b491190c50c3802ef53328a10207051b8878ba3a`
- For Windows computers only. Mac, Linux, Chromebook and phones are not supported yet.
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1, 0.2.0, 0.2.1, 0.2.2 or 0.2.3: quit AlphaDesk from the tray first. Your data, your settings, your AlphaDesk password and your saved BRAIN sign-in are kept. This version adds to the database; before it does, AlphaDesk saves a copy of the database in the `backups` folder inside the data folder.

- Datasets, field lists and the Builder have an Underutilized filter, and the field CSV has an underutilized column: choose "All", "Underutilized only" or "Not underutilized". The mark is BRAIN's own, kept with the list on your PC. A list saved before the mark was kept shows "not known" with a Refresh button beside it. Earlier versions had no such filter: "themed" is something else.
- Copy, Download and Send use only the rows you see, or the ticked ones among them. The button says how many. A ticked row that a filter hides is left out, and the page says so.
- Star an alpha to keep it in Favorites, on this computer only. Nothing is sent to BRAIN, and BRAIN's own favorite mark is not read or changed. Each BRAIN user has their own list. Signed out of BRAIN you can still read and copy the list, not change it.
- Delete grids you no longer need. Results are kept, and you can restore a grid for 30 days. A grid whose run is going cannot be deleted until the run has finished or is canceled.
- Vector fields: you see the final expression before the run and can choose the operator.
- Results show the theme names from BRAIN's own check.
- Osmosis lock time is shown in US Eastern time first, then your own.
- Fixed: with a simulation reserve set, one extra row could be sent at the start of a day.
- AlphaDesk still never submits alphas, and Osmosis points remain the only thing it can change on your BRAIN account, only when you switch that on and confirm.

## 0.2.3

"Forgot password?" on the login screen sets a new AlphaDesk password and keeps your work. Send to BRAIN no longer stays off after another scope was sent. Buttons that are off say why. In Datasets you can copy only the ticked fields. The points table has "Tick all". The planner's limit for one dataset follows the length of your list.

- File: `AlphaDesk-Setup-0.2.3.exe`, 27,381,499 bytes (26.1 MB)
- SHA-256: `56e9f933a3b097c0c6b17cb06e543861f44f9cb355387929dba4c46f0dd3ba91`
- For Windows computers only. Mac, Linux, Chromebook and phones are not supported yet.
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1, 0.2.0, 0.2.1 or 0.2.2: quit AlphaDesk from the tray first. Your data, your settings, your AlphaDesk password and your saved BRAIN sign-in are kept. Coming from 0.2.2 the database is not changed; coming from an older version tables are added, and AlphaDesk saves a copy of the database in the `backups` folder inside the data folder first.

- "Forgot password?" sets a new AlphaDesk password and keeps your work: the link is under the password box on the login screen. You type RESET to confirm. Your grids, runs, results, settings, drafts and Osmosis backups are kept. The saved BRAIN email, password and session are removed from this PC first, and you enter them again; the authenticator code is switched off. It also works while the login is locked after five wrong tries. Everything happens on your PC: AlphaDesk cannot look a password up, and nothing is sent anywhere.
- Send to BRAIN no longer stays off after another scope was sent: after you had sent one scope and closed its card, the button stayed off on every other scope, with no reason shown, until AlphaDesk was restarted. A list of changes left open for more than 10 minutes could also make the button disappear. Both are put right.
- Buttons that are off say why: whenever "Send to BRAIN…" is off, the reason is beside it in plain words, with the button that puts it right or takes you there: the total is not 100,000, fewer than 10 alphas, a date not known, a run or a fetch in progress, signed out of BRAIN, too close to the lock. The other main buttons of the app do the same.
- Copy only the ticked fields: in a dataset's field list, with one or more fields ticked, "Copy CSV" and "Download CSV" ask "Only the ticked fields" or "All fields shown". Ticks hidden by a filter still count, and the page says so. With nothing ticked the buttons work as before. "Add another list" reads the file either way.
- "Tick all" in the points table: the planner's "Entered by hand" column has one box that ticks or clears every row. The ticks only help you keep track when you enter points on BRAIN yourself; Send to BRAIN always sends the whole plan. With sending switched on, the ticks are folded away behind "Enter by hand instead".
- The planner's limit for one dataset follows the length of your list: about 20% of the alphas actually in the list, not of the 25 aimed for. If that would leave fewer than 10 alphas, 10 are kept and the page says the limit could not be met.
- The window that lists the changes before a send no longer runs out of its frame.
- AlphaDesk still never submits alphas, and Osmosis points remain the only thing it can change on your BRAIN account, only when you switch that on and confirm.

## 0.2.2

What you type or paste is now kept when you change page or restart AlphaDesk. You can add a second field list to the first, and send fields straight from Datasets. Code is readable in dark mode. The Builder asks for your own reason at step 1. New for Osmosis: your Daily Osmosis Rank and its history, whether each scope counts and when points lock, and an Osmosis Planner that suggests a spread-out list and splits the points. It leaves out alphas you submitted before you became a consultant, because BRAIN does not allow Osmosis points on them, and the parent of a region-agnostic alpha. If you switch it on, AlphaDesk can send those points to BRAIN after you confirm. This is the only thing it can change on your account; it never submits alphas.

- File: `AlphaDesk-Setup-0.2.2.exe`, 27,362,641 bytes (26.1 MB)
- SHA-256: `c570424dee3d17b730da95e02978c5d338df8849d3641a497a4ae169cc1a424c`
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1, 0.2.0 or 0.2.1: quit AlphaDesk from the tray first. Your data and settings are kept. This version adds tables to the database; before it does, AlphaDesk saves a copy of the database in the `backups` folder inside the data folder.

- Your work is kept: what you type, paste or tick in the Lab, the Builder, the Grids editor, Super, Datasets and Report a problem stays when you change page, press Back, or quit and start AlphaDesk again. The page says "Draft kept". "Clear" empties a box and offers Undo.
- Add a second field list to the first: "Add another list" under a field box adds the new fields below the ones already there. Nothing in the box is replaced, fields already there are not added twice, and a line that is not a field is shown, not added. A list for another region asks before it is added.
- Send fields straight from Datasets: tick fields in a dataset and send them to the Lab or the Builder.
- Code is readable in dark mode: the code editor follows the app's theme, in Dark and in Light.
- The Builder asks for your own reason at step 1: a library idea sentence left unchanged no longer gets through to step 4. When Next is off, the page says why and where to put it right.
- Your Daily Osmosis Rank and its history: the rank BRAIN gives you each day, its averages over the last 7 and 28 recorded days, and a chart. One reading a day is kept on your PC. A day at 0 is shown as 0 and left out of the averages.
- Whether each Osmosis scope counts, and when points lock: a scope counts with exactly 100,000 points on at least 10 alphas, and BRAIN needs 3 scopes that count. AlphaDesk shows each scope, the verdict, and the next lock in your own time zone.
- Osmosis Planner: from your own submitted alphas of one scope it suggests a spread-out list by rules you can see and switch off, and splits the points so that they add up to exactly 100,000. It says what it could not check. It shows how the list would have done on the PnL you already have, and gives a table to enter on BRAIN by hand.
- Sending Osmosis points, only if you switch it on: Settings has "Let AlphaDesk send Osmosis points to BRAIN", off to begin with. With it on, the Planner reads the scope again from BRAIN, lists every change, and waits for your tick and your click. Your old points are saved first and "Put back my old points" restores them the same way. If BRAIN refuses a change or does not answer, the sending stops and shows BRAIN's own words; nothing is sent a second time by itself.
- Alphas BRAIN does not pay for are left out of Osmosis: BRAIN does not allow Osmosis points on an alpha you submitted before you became a consultant. The Planner reads the date you became a consultant from BRAIN, leaves those alphas out of every plan, and says so beside each. There is no switch for this rule. The scope verdicts count only alphas that can take points and say how many cannot. If BRAIN still refuses an alpha for this reason, AlphaDesk remembers it on your PC, names it, and offers "Put back my old points" or "Build the plan again without it"; it does not offer to continue into the same refusal. While a scope is half changed, the page shows its present total and that it does not count until it is 100,000 again.
- The Planner says when it could not check the spread over datasets: when the dataset of more than a fifth of the list is not known on your PC, an amber line says so, and one button loads the Datasets lists for that scope and builds the list again.
- A change BRAIN accepted without showing the new number is read again, never sent twice: when BRAIN answers a change without an error but its answer does not hold the new points, AlphaDesk no longer stops at once. It reads that alpha up to three times, about 3, 8 and 20 seconds later. If a reading shows the points, the change counts as made ("confirmed by reading it again") and the sending goes on. If none does, the sending stops and names the alpha, the points sent and the points read. The check at the end reads an alpha that differs again in the same way before it reports it. Stop works while it waits.
- Region-agnostic alphas: the parent of a region-agnostic alpha is never put in a plan, because its points go to its regional parts; there is no switch for this. The parts themselves are ordinary candidates and are marked "part of a region-agnostic alpha". For an alpha without a test block, the Planner takes the last full year of its yearly figures.
- This is the only thing AlphaDesk can change on your BRAIN account. It never submits alphas, and it never asks for the consultant leaderboard.

## 0.2.1

Choose how many simulations run at a time, from 1 to 8; AlphaDesk steps down by itself to what BRAIN allows for your account. Today's simulation count now comes from BRAIN itself. Rows you already simulated are reused instead of being sent again. When BRAIN asks you to confirm it's you, AlphaDesk walks you through the check. A new Report a problem button makes a text file you can read and send yourself. The Builder's row limit can be changed in Settings.

- File: `AlphaDesk-Setup-0.2.1.exe`, 27,228,664 bytes (26.0 MB)
- SHA-256: `45a380945dbe2676a19cc5b0f2f200f2147ed0d8f33c5c6ec82a68257b2e6568`
- The installer is not code-signed: Windows SmartScreen will warn. Compare the SHA-256 first, then choose **More info**, **Run anyway**. The steps are in the README.
- Installs over 0.1.0, 0.1.1 or 0.2.0: quit AlphaDesk from the tray first. Your data and settings are kept. This version adds columns to the database; before it does, AlphaDesk saves a copy of the database in the `backups` folder inside the data folder.

- Simulations at a time: choose 1 to 8 when you start a run, with the usual number set in Settings (3 to begin with). If BRAIN allows fewer for your account, AlphaDesk says so on the run, uses that number, and remembers the highest BRAIN has accepted.
- Today's simulation count from BRAIN: the tile shows how many simulations BRAIN says you have used and have left today, and the time to the reset. AlphaDesk keeps some in reserve (50 to begin with, set in Settings): when the reserve is reached the run pauses, no row fails, and you resume after the reset or after lowering the reserve.
- Rows already simulated are reused: when a row is the same expression with the same settings as one you already simulated, AlphaDesk uses the stored result and sends nothing. The preview says how many simulations this saves. "Run again" on a row, or one tick for the whole grid, sends it anyway.
- BRAIN's identity check: when BRAIN asks you to confirm it's you, AlphaDesk shows three steps. Open the verification page (or copy the link to do it on your phone), complete the check there, then press "I've finished". AlphaDesk opens only a page on BRAIN's own address, does not check again by itself, and never stores the link.
- If BRAIN wants a reCAPTCHA or has locked sign-in for a time, AlphaDesk says so in plain words instead of calling it a wrong password. It never signs in by itself.
- Report a problem: a button in Settings, in the tray menu and on every error. It makes a text file with the app version, the last log lines and the last error. Emails, passwords, ids, expressions, field, dataset and grid names are replaced by markers before the file is shown. You read it, save it where you choose, and send it yourself. AlphaDesk sends it nowhere.
- Builder row limit: "Rows in a Builder grid" in Settings, 12 to begin with, 50 at most.
- The operator limit is now a warning, not a block: AlphaDesk's count is an estimate and BRAIN is the judge, so a row over the limit can still be saved and run.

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
