## Steps

1. Download latest build from https://github.com/Lone-Coder/letsencrypt-win-simple/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run letsencrypt.exe with administrator privileges.
4. You will be given options to choose, the most simple is ```A: Get certificates for all hosts```
5. The program will get the certificate from letsencrypt, install it and set the binding in IIS.
6. Test the https version of a site with your browser and you should see that it's working!

The program also adds a Windows Task Scheduler task to automatically renew the certificate. You should open it and change the `run whether user is logged on or not` setting (see this page for more details: [Windows task scheduler settings](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Windows-Task-Scheduler-Settings))

## More information

- [Command line examples](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)
- [Application and config settings](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Application-Settings)
- [Command line arguments](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments)
- [IIS 7.5 and lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower)
- [How to create a SAN certificate](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Create-a-SAN-certificate)