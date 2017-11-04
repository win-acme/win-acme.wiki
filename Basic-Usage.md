## Installation

1. Download latest build from https://github.com/Lone-Coder/letsencrypt-win-simple/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run letsencrypt.exe with administrator privileges.
4. Follow the instructions on the screen to configure your certificate.
5. The program adds a task to the Windows Task Scheduler to automatically renew the certificate.

## How it works 

### Interactive

1. A registration with Let's Encrypt is created
2. You choose 'N' in the main menu to create a new certificate
3. You choose your [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) to determine which domain(s) the certificate should be issued for.
4. You choose your [validation plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Validation-Plugins) to choose how you will prove your ownership of the domain(s) to the ACME server.
5. The program handles all communication with Let's Encrypt and saves the issued certificate to the Certificate Store or the IIS [CCS](https://blogs.msdn.microsoft.com/kaushal/2012/10/11/central-certificate-store-ccs-with-iis-8-windows-server-2012/).
6. The program either creates/updates IIS bindings or runs a script to finish installing.

### Unattended

Everything that can be done interactively, can also be done unattended by settings the right command line arguments(https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments).

### Renewal

A single scheduled task is responsible for renewing *all* certificates created by the program. The task runs every day, but individual certificates are renewed only every 60 days. The renewal process can be monitored from the Windows Event Viewer.

## Support

LEWS works best with IIS version 8 or higher, because older version do not support [SNI](https://en.wikipedia.org/wiki/Server_Name_Indication). Read the [IIS 7.5 and lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower) Wiki page for more details. Non-IIS deployment scenarios are possible by running a [script](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script) after creating the certificate.