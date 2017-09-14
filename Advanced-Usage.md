### Overview
There are always situations where things don't just work out of the box, so this section describes what is happening under the hood and some more advanced techniques for using this tool.

### How letsencrypt-win-simple works

1. Initiates application with the [application settings](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Application-Settings)
2. Creates an answer file at ``` {your domain}/.well-known/acme-challenge/{token} ```
3. Requests a certificate from LetsEncrypt, who ping back a request for the answer file in the correct location
4. Certificate is received, pfx, pem, der, and json files with keys are stored here:

    `C:\Users\{Administrator}\AppData\Roaming\letsencrypt-win-simple\httpsacme-v01.api.letsencrypt.org`
5. Certificate is loaded into certificate (mmc snap in) or central store (if specified)
6. IIS bindings are updated to add the certificate to the correct domain.
7. The renewal is set up (default is 60 days) by adding a daily scheduled task that calls ```letsencrypt-win-simple --renew```. This checks for a registry key at this location:

   `HKEY_LOCAL_MACHINE\Software\letsencrypt-win-simple\https://acme-v01.api.letsencrypt.org/\Renewals`
   - **Date** : renewal date after which the daily task will renew this certificate
   - **Binding** : details of sites included
   - Other parameters : as specified when certificate was created

    (Older versions used HKEY_CURRENT_USER instead. HKEY_CURRENT_USER keys take precedence, if present.)

### Web.config file
Web.config file modification to get IIS to serve the answer files correctly, [more details here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config).

### Custom install script
Run a custom script after the certificate has been installed, [more details here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).