# WeekSplit

**Weekly Excel files from KoboToolbox** · public beta 1.0.0-beta.1 · Windows 11 (64-bit)

WeekSplit retrieves the submissions of a KoboToolbox form, splits them by week into Excel files, saves them in a folder you choose with a backup, and only then, if you ask it to, deletes those submissions from Kobo. Everything runs on your PC: nothing is sent to its developer.

- **Download**: [WeekSplit 1.0.0-beta.1](https://github.com/weeksplit/weeksplit/releases/tag/v1.0.0-beta.1) (pre-release), with `SHA256SUMS.txt` to check the download
- **Website and user guide**: https://weeksplit.github.io
- **What's new**: [RELEASE-NOTES.md](RELEASE-NOTES.md)
- **Privacy policy**: [PRIVACY.md](PRIVACY.md)
- **Disclaimer**: https://weeksplit.github.io/disclaimer.html

## Requirements

**You need**: Windows 11 (64-bit), a KoboToolbox account and its API token, and a folder for the files. Windows 10 should work but hasn't been tested in this beta.

WeekSplit is not code-signed yet, so Windows warns you before you install it. The website explains what to click, and how to check the download.

## Safety

- **Dry-run is on by default**: WeekSplit deletes nothing from Kobo until you turn it off.
- **A backup, always**: only the submissions of a run whose files are saved and checked, and whose backup is written, can be deleted.
- **You type the number** of submissions before any deletion. A scheduled run never deletes on its own.

Deleting from Kobo is permanent. Before your first deletion, keep your own export of the form from Kobo.

## Source code

The source code will be published in this repository the week after this beta, under the same licence.

## Licence

WeekSplit is free software under the [MIT License](LICENSE). © 2026 Pyabalo Victor Komou.

WeekSplit is an independent project, not affiliated with or endorsed by KoboToolbox.

## Contact

Support and privacy questions: weeksplit@gmail.com. Please don't send your Kobo API token, the contents of your submissions, or screenshots that show personal data.
