## Support

- Windows 2008 R2 or higher (though Windows 2008 has been reported to work)
- .NET Framework 4.7.2 or higher (note for [Exchange](https://docs.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix?view=exchserver-2019) admins)
- IIS is not required, but it works best with IIS 8.0+. See [[IIS 7.5 and lower|IIS-7.5-and-Lower]] for more details.

## Installation

1. Download the latest build from https://github.com/PKISharp/win-acme/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run wacs.exe (requires administrator privileges).
4. Follow the instructions on the screen to configure your renewal.
5. The program adds a task to the [[Task Scheduler|Task-Scheduler]] to automatically renew the certificate.

## How it works 

### Interactive (simple)

1. Choose 'N' in the main menu to create a new certificate.
2. Choose a [[target plugin|Target-Plugins]] that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on all the bindings for an IIS site, or manual input.
3. A registration with the ACME server is created, if it doesn't already exist.
4. The program talks the ACME server to validate your ownership of the domain(s) that you which to issue for. In simple mode we rely on `HTTP-01 SelfHosting` validation, which means that the ACME server requests a file like `http://www.example.com/.well-known/acme-challenge/[random]` and your server will be expected to respond with another random string. We runs our own listener on port 80 to answer those challenge requests. Getting validation right is often the most tricky part of getting an ACME certificate. If there are problems please check out some [[common issues|Validation-issues]] or use the advanced mode to try another validation method.
5. After validating the domains, a certificate request is prepared by a [[CSR plugin|CSR-Plugins]].
6. The certificate request is submitted to the ACME server and the signed response saved to a (Central) Certificate Store using a [[store plugin|Store-Plugins]]. If you're not sure what this means, the defaults should be fine.
7. The program tries to update or create bindings in IIS using the new certificate.

### Interactive (advanced)

1. Choose 'M' in the main menu to create a new certificate in advanced mode
2. Choose a [[target plugin|Target-Plugins]] that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on all the bindings for an IIS site, or manual input.
3. Choose a [[validation plugin|Validation-Plugins]] that will be used to prove ownership of the domain(s) to the ACME server. SelfHosting is the recommended one, but for wildcard certificates only DNS based validation is possible.
4. Choose one or more [[installation plugins|Installation-Plugins]] that will be after the certificate has been requested.
5. A registration with the ACME server is created, if it doesn't already exist.
6. The program talks the ACME server to validate your ownership of the domain(s) that you which to issue for.
7. After validating the domains, a certificate request is prepared by a [[CSR plugin|CSR-Plugins]].
8. The certificate request is submitted to the ACME server and the signed response saved to a (Central) Certificate Store using a [[store plugin|Store-Plugins]].
9. The program runs the requested installation steps.

### Unattended

Everything that can be done interactively, can also be done unattended by settings the right [[command line arguments|Command-Line]].

### Renewal

A single [[scheduled task|Task-Scheduler]] is responsible for renewing *all* certificates created by the program. The task is created by the program itself after successfully issuing the first certificate. The task runs every day, but individual renewals are executed only every 55 days (based on the date of their last successful run) **or** when the program detects a change in the target (e.g. a new binding added to an IIS site). The process can be monitored from the Windows Event Viewer.