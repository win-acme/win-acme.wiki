The "simple" mode works for most users, but there are many reasons to go for "advanced" mode. For example:

- You don't have or use IIS
- You are requesting a wildcard certificate (and thus need DNS validation)
- Port 80 is blocked and doesn't get to your server
- You are load balancing
- You need to run a script to install the certificate to your application, e.g. Exchange
- ...

### Interactive

This describes the basic steps of an advanced mode request. It touches on concepts described [[here|Plugins]], because it exposes more of the internal logic of the program to you as user to use to your advantage.

1. Choose `M` in the main menu to create a new certificate in advanced mode
2. Choose a [[target plugin|Target-Plugins]] that will be used to determine for which domain(s) the certificate should be issued. This can for example be based on the bindings for an IIS site, or manual input.
3. Choose a [[validation plugin|Validation-Plugins]] that will be used to prove ownership of the domain(s) to the ACME server. Here you will find the full range of handlers that the program has to offer for [[HTTP-Validation-Plugins|HTTP-01]] and [[DNS-Validation-Plugins|DNS-01]]. 
4. [[CSR plugin|CSR-Plugins]] is selected based on the [[command line|Command-line]].
5. [[Store plugin|Store-Plugins]] is selected based on the [[command line|Command-line]].
6. Choose one or more [[installation plugins|Installation-Plugins]] that will be run after the certificate has been requested. The standard IIS option from simple mode is of course available, but also the powerful [[script|Install-script]] installer.
7. A registration with the ACME server is created, if it doesn't already exist. You will be asked to agree to the terms of service and to provide an email address that the server administrators can use to contact you.
6. The program talks the ACME server to validate your ownership of the domain(s) that you which to issue for.
7. After validating the domains, a certificate request is prepared by the [[CSR plugin|CSR-Plugins]].
8. The certificate request is submitted to the ACME server and the signed response saved to a (Central) Certificate Store using a [[store plugin|Store-Plugins]].
9. The program runs the requested installation steps.

### Unattended

By providing the right [[command line arguments|Command-Line]] you can do everything that is possible in interactive mode, and more. Specifically control over CSR and Store plugins is only available with command line options.
