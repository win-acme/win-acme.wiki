## Support

- Windows 2008 R2 or higher (though Windows 2008 has been reported to work)
- .NET Framework 4.7.2 or higher ([note](https://docs.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix?view=exchserver-2019) for Exchange admins)
- IIS is not required, but *if* you do use IIS, it's best with version 8.0+. See [[IIS 7.5 and lower|IIS-7.5-and-Lower]] for more details.

## Installation

1. Download the latest version of `win-acme-v2.x.x.x.zip` from https://github.com/PKISharp/win-acme/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run `wacs.exe` (requires administrator privileges).
4. Follow the instructions on the screen to configure your renewal.
5. After creating your first certificate, the program will ask you if you want to renew automatically. When you answer yes the program adds a task to the [[Task Scheduler|Task-Scheduler]] to run itself daily. You can also set this up at a later time.

## How it works 

### Interactive (simple mode, only for IIS users)

1. Choose `N` in the main menu to create a new certificate.
2. Choose a [[target plugin|Target-Plugins]] that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on the bindings of an IIS site, or manual input.
3. A registration with the ACME server is created, if it doesn't already exist.
4. The program talks the ACME server to validate your ownership of the domain(s) that you which to create a certificate for. In simple mode we rely on so-called `SelfHosting` validation, which means that the ACME server send a couple of requests like `http://www.example.com/.well-known/acme-challenge/[random]` and we will be expected to respond with another random string. We run our own listener on port 80 - side by side with IIS - to answer those challenges. Getting validation right is often the most tricky part of getting an ACME certificate. If there are problems please check out some [[common issues|Validation-issues]].
5. After validating the domains, a certificate request is prepared by a [[CSR plugin|CSR-Plugins]]. If you're not sure what this means, the defaults should be fine!
6. The certificate request is submitted to the ACME server and the signed response saved to a (Central) Certificate Store using a [[store plugin|Store-Plugins]]. If you're not sure what this means, the defaults should be fine!
7. The program tries to update or create bindings in IIS using the new certificate.

### Unattended

Everything that can be done interactively, can also be done unattended by settings the right [[command line arguments|Command-Line]].

### Renewal

A single [[scheduled task|Task-Scheduler]] is responsible for renewing *all* certificates created by the program. The task is created by the program itself after successfully issuing the first certificate. The task runs every day, but individual renewals are executed only every 55 days (based on the date of their last successful run) **or** when the program detects a change in the target (e.g. a new binding added to an IIS site). The process can be monitored from the Windows Event Viewer and you can set up [[email notifications|Application-Settings]].