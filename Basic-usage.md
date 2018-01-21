## Support

- Windows 2008 R2+
- .NET Framework 4.6+
- IIS is not required, but if you are using it, note that LEWS works best with IIS 8+. See [IIS 7.5 and lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower) for more details.

## Installation

1. Download latest build from https://github.com/Lone-Coder/letsencrypt-win-simple/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run letsencrypt.exe with administrator privileges.
4. Follow the instructions on the screen to configure your certificate.
5. The program adds a task to the Windows Task Scheduler to automatically renew the certificate.

## How it works 

### Interactive (simple)

1. Choose 'N' in the main menu to create a new certificate
2. Choose a [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) that will be used to determine for which domain(s) the certificate should be issued.
3. A registration with the ACME server is created, if it doesn't already exist.
4. The program talks the ACME server to request, validate and issue the certificate, saving it to the Certificate Store or the [CCS](https://blogs.msdn.microsoft.com/kaushal/2012/10/11/central-certificate-store-ccs-with-iis-8-windows-server-2012/).
5. The program tries to update or create bindings in IIS using the new certificate.

### Interactive (advanced)

1. Choose 'M' in the main menu to create a new certificate in advanced mode
2. Choose a [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) that will be used to determine for which domain(s) the certificate should be issued.
3. Choose a [validation plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Validation-Plugins) that will be used to prove ownership of the domain(s) to the ACME server.
4. Choose one or more [installation plugins](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Installation-Plugins) that will be after the certificate has been requested.
5. A registration with the ACME server is created, if it doesn't already exist.
6. The program talks the ACME server to request, validate and issue the certificate, saving it to the Certificate Store or the [CCS](https://blogs.msdn.microsoft.com/kaushal/2012/10/11/central-certificate-store-ccs-with-iis-8-windows-server-2012/).
7. The program runs the requested installation steps.

### Unattended

Everything that can be done interactively, can also be done unattended by settings the right [command line arguments](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments).

### Renewal

A single scheduled task is responsible for renewing *all* certificates created by the program. The task runs every day, but individual certificates are renewed only every 55 days. The renewal process can be monitored from the Windows Event Viewer.