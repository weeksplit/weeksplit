# WeekSplit 1.0.0-beta.1

*Weekly Excel files from KoboToolbox · public beta · 24 December 2026*

WeekSplit retrieves the submissions of a KoboToolbox form, splits them by week into Excel files with a backup, and only when you approve it, deletes them from Kobo. It runs on your Windows PC: nothing is sent to its developer.

## Download

- `WeekSplit-1.0.0-beta.1-setup.exe`: Windows 11 (64-bit). Windows 10 should work but hasn't been tested in this beta. Installs for your Windows user only, without administrator rights.
- `SHA256SUMS.txt`: to check the download. In PowerShell, `Get-FileHash .\WeekSplit-1.0.0-beta.1-setup.exe` must show the same number.

Website and user guide: https://weeksplit.github.io

## What it does

- **A first start in three steps**: your Kobo server (Global, EU or your own) and API token, the folder for the files, and how they are named. **Dry-run is on**: nothing is deleted from Kobo until you turn it off.
- **A weekly run in six steps**: choose the form and the submissions (by question, validation status and date), preview them, split them by week with your own file, folder and sheet names, save the files (each one read back and checked) with a backup, then delete from Kobo only after every check passes again and you type the number of submissions.
- **Attachments**: download them, then delete; keep them on Kobo; or delete them without a copy, after an extra confirmation.
- **Saved runs**, by hand or on a schedule (Windows Task Scheduler, even with WeekSplit closed). A scheduled run never deletes on its own: it saves the files and waits for your approval.
- **Submissions edited on Kobo after they were saved are never deleted**: WeekSplit finds them, and *Export corrections* saves them again.
- **Uninstall** removes the app, its shortcuts and your scheduled tasks. *Also remove my data* (unticked) also removes your settings, history, logs, saved token and downloaded working data. Backups and exported files are never removed.

## Before you install

- **WeekSplit is not code-signed yet.** Windows warns you: *Windows protected your PC* → **More info** → **Run anyway**. With **Smart App Control** on (Windows 11), Windows blocks it without that choice: the user guide explains.
- It needs the **Microsoft Edge WebView2 Runtime**, already part of Windows 11.
- **The first launch can take up to a minute.**
- **Before your first deletion, keep your own export of the form from Kobo.**

## Known limitations

- Windows only, in English.
- Not code-signed yet (the warnings above).
- Files go to folders on your PC. A SharePoint library synced with OneDrive on your PC works as one.
- One run at a time.
- No automatic update check: new versions are announced on the website.
- This is a beta: please report anything that goes wrong.

## Licence, disclaimer and privacy

WeekSplit is free software under the MIT License. The disclaimer and the privacy policy are in the app (**Settings → About**) and on the website. The source code will be published the week after this beta, under the same licence.

## Contact

Support and privacy questions: weeksplit@gmail.com
