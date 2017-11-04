Conceptually LEWS works by chaining together four plugins, which can be 'mixed and matched' to support many use cases.

1. A [target plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Target-Plugins) provides information about (potential) certificates to create.
2. A [validation plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Validation-Plugins) provides the ACME server with proof that you own a hostname.
3. A [store plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Store-Plugins) places the issued certificate in a location where it becomes accessible for your application(s).
4. An [install plugin](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Installation-Plugins) optionally makes changes to your application(s) to start using the new certificate.