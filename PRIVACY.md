# WeekSplit — Privacy Policy

*Last updated: 24 December 2026 · Applies to WeekSplit 1.0.0-beta*

## In short

WeekSplit is a local Windows desktop application. It does not require a WeekSplit account, operate its own data server or send usage information to its developer.

It connects to the KoboToolbox server you configure. Your application data, credentials, retrieved submissions, exported files and backups are stored locally on your computer or in folders you explicitly choose.

## 1. What WeekSplit stores, and where

WeekSplit stores different types of information in different locations:

- **Settings, form information and run history:** stored in the application's local database, under `%APPDATA%\WeekSplit`.
- **Logs:** stored in `%APPDATA%\WeekSplit\logs`. Logs record operational information, such as the Kobo server address, form IDs, run numbers and counts, the names of scheduled tasks (which include your Windows account's security identifier), the program's location on your computer and, when an error occurs, the files or folders involved. These locations can include your Windows user name. Logs do not intentionally contain submission content, passwords or authentication tokens.
- **Your Kobo API token:** stored in Windows Credential Manager, under the WeekSplit service, with one credential entry for each Kobo server you saved a token for. Changing the server in Settings does not remove the previous server's entry. The token is not stored in the application's database or ordinary configuration files.
- **Retrieved submission data and temporary working files:** stored locally under `%APPDATA%\WeekSplit\runs`. This includes raw submission data, intermediate processing files and generated workbooks.
- **Weekly Excel files, attachments and backups:** stored in the output and backup folders configured by the user.

Temporary working data is automatically removed once a run has ended and its retention period has passed: 30 days by default, which you can change in Settings → Local & backup (from 1 to 365 days). The removal takes place during the background cleanup the application performs at startup. This applies to completed, simulated and abandoned runs, and to runs whose submissions were kept on KoboToolbox, including scheduled runs waiting for your approval. The working data of a discarded run is removed immediately. An unfinished run keeps its working data until it ends. This cleanup does not remove exported files or permanent backups.

`%APPDATA%` is part of your Windows roaming profile. In organizations that use roaming profiles or folder redirection, Windows may copy it, including the retrieved submission data and the logs, to the organization's servers.

Backups and exported files may contain personal or confidential information collected through your KoboToolbox forms. You are responsible for protecting these files.

## 2. What WeekSplit connects to

WeekSplit communicates with:

- **Your KoboToolbox server:** the server configured in Settings → Kobo. WeekSplit connects to it to list forms, retrieve submissions, download attachments and, only following the required safeguards and your explicit confirmation, delete submissions.

WeekSplit does not send usage statistics, analytics, telemetry or automatic crash reports to its developer or other third parties. It does not automatically check for application updates.

The application window uses Microsoft Edge WebView2, a Windows component, to display WeekSplit's local interface. WeekSplit disables WebView2's background network connections and component-update checks.

A secure-DNS check through your computer's configured DNS provider may nevertheless occur. This communication is independent of WeekSplit's Kobo data-processing operations.

Links to external help pages and websites open in your default web browser. The privacy practices of those websites apply when you visit them.

## 3. Scheduled runs and notifications

WeekSplit uses Windows Task Scheduler to execute saved run profiles under your Windows user account.

Scheduled runs do not automatically delete submissions from KoboToolbox. They retrieve, process, save and verify files, then wait for your explicit approval before any deletion can take place.

Windows notifications and run reports provide operational information, such as run status, counts and generated file information. They do not contain the actual contents of your submissions or attachments.

## 4. Cloud-synchronized folders

The public beta saves files to local folders selected by the user.

If you choose a folder synchronized by a cloud service, such as OneDrive, SharePoint synchronization or Google Drive, that service may upload and store the files according to its own privacy policy and terms.

WeekSplit does not control how these external services process or retain your files.

Because backups may contain personal or confidential information, we recommend keeping the backup folder outside synchronized or shared locations, unless you have explicitly assessed and accepted the associated risks.

WeekSplit warns you in Settings → Local & backup when OneDrive synchronizes the backup folder, and then suggests a folder OneDrive does not synchronize. It recognizes only OneDrive: it cannot tell whether another service synchronizes a folder.

## 5. Your data on KoboToolbox

Your forms and submissions remain on your configured KoboToolbox server until you authorize an operation that deletes them.

WeekSplit does not control the privacy, security, retention or availability of your KoboToolbox server. These matters are governed by the policies of KoboToolbox or the organization operating your self-hosted server.

## 6. What the developer receives

WeekSplit does not automatically transmit your application data, Kobo credentials, submissions, attachments, logs or usage information to its developer.

If you contact the developer, the developer receives the information you voluntarily include in your message and any files you choose to attach. This information is used to respond to your request.

Please do not send your Kobo API token, submission contents, confidential information or screenshots containing personal data when requesting support.

## 7. Your control over your data

You remain in control of your locally stored information.

- You can remove your Kobo API token from Windows Credential Manager at any time (WeekSplit itself has no button for this). Doing so prevents WeekSplit from authenticating with that credential until you configure it again.
- You can choose where your exported files and backups are stored.
- You can delete exported files and backups yourself when they are no longer required.
- When uninstalling WeekSplit, you can select **Also remove my data** to remove the application's settings, run history, logs and saved credentials (the token entries of every Kobo server WeekSplit knows), the retrieved submission data and temporary working files under `%APPDATA%\WeekSplit\runs`, and the copies of the application's database made before updates.
- If you uninstall without selecting this option, application data may remain on your computer.
- Installing and uninstalling WeekSplit each write a log file in your Windows temporary folder (`%TEMP%`): the installer's *Setup Log* file, and `WeekSplit-uninstall.log`. They record the folders and files concerned, which can include your Windows user name, and the uninstall log names the Kobo servers whose saved tokens were removed, never the tokens themselves. These two files remain after uninstallation, and you can delete them.

**Important:** WeekSplit deliberately does not delete your exported files or backups during uninstallation. These files may contain the only remaining copies of submissions previously deleted from KoboToolbox. You must remove them yourself when appropriate.

## 8. The WeekSplit website

This policy applies to the WeekSplit desktop application.

The WeekSplit website is a static site hosted on GitHub Pages. It uses no analytics and sets no cookies of its own. GitHub, as its host, may keep technical logs of visits and downloads under its own privacy policy.

## 9. Changes to this policy

This policy may be updated to reflect changes to WeekSplit's functionality, data handling or applicable requirements. The date of the latest revision is shown at the top of this policy.

One acceptance covers the disclaimer and this privacy policy. If either text changes, WeekSplit asks you to accept them again before you continue.

## 10. Contact

For privacy-related questions, support requests or concerns about WeekSplit's data handling, contact:

**WeekSplit Support:** weeksplit@gmail.com

Website: https://weeksplit.github.io
