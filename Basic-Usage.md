## Steps

1. Download latest build from https://github.com/Lone-Coder/letsencrypt-win-simple/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run letsencrypt.exe with administrator privileges.
4. Follow the instructions on the screen to configure your certificate.
5. The program will validate, create and install it.

The program also adds a task to the Windows Task Scheduler to automatically renew the certificate.

## How it works

1. It scans IIS for bindings with host names so you may need to add one for this client to work.
2. The client will write out an answer file to the web server directory that needs to be visible to the ACME server to verify domain ownership. See [IIS answer file issues](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-answer-file-issues) if this isn't working.
3. Certificate .pfx files are written to disk as well as imported into the windows certificate store. 
4. The client can also create or update an IIS https binding.
5. **Automatic renewals should be fully working.** It will create a task in [Windows task scheduler](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Windows-Task-Scheduler-Settings) that will run each morning and update the certs automatically every 60 days. For renewals your web site must still be able to pass authorization via the answer file.

## Support
**Currently only IIS is supported.** There's no support for AWS or Azure sites yet. Pull requests for them are welcome. For more complicated scenarios try the [PowerShell Client](https://github.com/ebekker/letsencrypt-win/wiki/Example-Usage).

IIS 7.5 and lower don't support SNI. Read the [IIS 7.5 and Lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower) Wiki page for more details.
IIS 8+ fully support SNI and allow for multiple SSL certificates on the same IP address.

## More information

- [Command line examples](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)
- [Command line arguments](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments)
- [IIS 7.5 and lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower)
- [How to create a SAN certificate](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Create-a-SAN-certificate)
- More advanced settings: [Advanced Usage](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Advanced-Usage)