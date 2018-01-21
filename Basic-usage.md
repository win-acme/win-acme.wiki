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

1. Choose 'N' in the main menu to create a new certificate.
2. Choose a [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on all the bindings for an IIS site, or manual input.
3. A registration with the ACME server is created, if it doesn't already exist.
4. The program talks the ACME server to validate your ownership of the domain(s) that you which to issue for. While there are multiple methods to do so, in simple mode we rely on `http-01` validation, which means that the ACME server requests a file like `http://www.example.com/.well-known/acme-challenge/[random]` and your server will be expected to respond with another random string. In simple mode, this program runs its own internal web server to answer those challenge requests. Getting validation right is often the most tricky part of getting a Let's Encrypt certificate. If there are problems please check out some [common issues](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Validation-issues) or use the advanced mode to try another validation method.
5. Upon validating the domains, the certificate is requested and saved to a (Central) Certificate Store using a [store plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Store-Plugins). If you're not sure what do to with this information, the defaults should be fine.
5. The program tries to update or create bindings in IIS using the new certificate.

### Interactive (advanced)

1. Choose 'M' in the main menu to create a new certificate in advanced mode
2. Choose a [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on all the bindings for an IIS site, or manual input.
3. Choose a [validation plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Validation-Plugins) that will be used to prove ownership of the domain(s) to the ACME server. SelfHosting is the recommended one.
4. Choose one or more [installation plugins](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Installation-Plugins) that will be after the certificate has been requested.
5. A registration with the ACME server is created, if it doesn't already exist.
6. The program talks the ACME server to validate your ownership of the domain(s) that you which to issue for.
7. Upon validating the domains, the certificate is requested and saved to a (Central) Certificate Store using a [store plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Store-Plugins).
8. The program runs the requested installation steps.

### Unattended

Everything that can be done interactively, can also be done unattended by settings the right [command line arguments](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments).

### Renewal

A single scheduled task is responsible for renewing *all* certificates created by the program. The task is created by the program itself after successfully issuing the first certificate. The task runs every day, but individual certificates are renewed only every 55 days. The renewal process can be monitored from the Windows Event Viewer.