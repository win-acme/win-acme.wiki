Store plugins are responsible for storing issued certificates in their permanent location(s). 

## CertificateStore
Default plugin, saves certificates to the Windows Certificate store. The store that should be used can be configured in [[letsencrypt.exe.config|https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Application-Settings]]. By default no store is configured, which triggers the following behaviour. If the `WebHosting` store exists (Windows 2012+ with IIS) then it's used. Otherwise the machine-level `My` store (better known as Personal) is used. The global default can be modified using `settings.config` or overridden for a specific certificate with the `--certificatestore` command line parameter.

## CentralSsl
Designed for the [Central Certificate Store](https://blogs.msdn.microsoft.com/kaushal/2012/10/11/central-certificate-store-ccs-with-iis-8-windows-server-2012/) introduced in Windows 2012. Creates a separate copy of the `.pfx` file for each hostname and places it in file system location provided by the `--centralsslstore` parameter. Using this store also triggers any created or updated IIS bindings to get the `CentralSSL` flag. 