# Bot Settings

![Azure App Service settings](./.attachments/settings-e1833ea7-2666-4ee4-b649-05883a1eee96.png)

Azure App Service has next settings:
- `ReportFileFormats` - semicolumn separated list of file formats to export history. Supported formats:  PDF;HTML;TXT;JSON.
- `RepotsFolderName` - Folder name in the user's root OneDrive folder to save exported reports.
- `SignInTimeoutSec` - Sign-in timeout. User has 5 minutes to login (300 sec) by  default.
- `UseCardUpdating` - Enables card refreshment. If enabled, the bot has interaction in the first message, updating it. Supported values: true, false.
- `GraphEndpointBaseUrl` - https://graph.microsoft.com
