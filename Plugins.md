Conceptually WACS works by chaining together five components, which can be 'mixed and matched' to support many use cases.

1. A [[target plugin|Target-Plugins]] provides information about (potential) certificates to create.
2. A [[validation plugin|Validation-Plugins]] provides the ACME server with proof that you own the domains(s).
3. A [[CSR plugin|CSR-Plugins]] determines the (type of) private key and extensions to use for the certificate.
4. One or more [[store plugins|Store-Plugins]] place the certificate in location(s) where they are accessible to your application(s).
5. One or more [[install plugins|Installation-Plugins]] make changes to your application(s) configuration.

Those interested in developing their own plugin for any of the five stages should start by reading about the [[architecture|Custom-plugins]].