To use certificates obtained with the help of LEWS with the Apache 2.4 server, you need to make settings in `Apache24\conf\extra\httpd-vhosts.conf` file:
```
Define CERTROOT "C:/Users/Username/AppData/Roaming/letsencrypt-win-simple/httpsacme-v01.api.letsencrypt.org"
Define SITEROOT "C:/web/www"
....
<VirtualHost *:443>
    ServerName domain.com
    DocumentRoot "${SITEROOT}/domain.com"
....
    SSLEngine on
    SSLCertificateFile "${CERTROOT}/domain.com-chain.pem"
    SSLCertificateKeyFile "${CERTROOT}/domain.com-key.pem"
</VirtualHost>
```
If you want to use your own folder to store certificates, you can use this cmd script is for copying (for example, with name `installcert.cmd`):
```
@echo off
if "%~1" == "" exit
if not exist "%2" md "%2" >nul
set certlist=%3-chain.pem,%3-key.pem
echo Script running...
for %%a in (%certlist%) do copy /y "%AppData%\letsencrypt-win-simple\%1\%%a" "%2\" >nul && echo. [INFO] Install %%a to Certificate Store in %2... OK || echo. [WARN] Install certificate %%a fieled!
echo. [INFO] Restarting service...
C:\Apache24\bin\httpd.exe -k restart
echo. [INFO] Service restarted.
echo. [INFO] Script finished.
```
This script is called with parameters:
`LEWSuriDirectory CertFolder DomainName`

For example:
```
letsencrypt.exe --baseuri https://acme-v01.api.letsencrypt.org --plugin manual --manualhost domain.com --webroot "C:\web\www\domain.com" --validationmode http-01 --validation filesystem --script "installcert.cmd" --scriptparameters "httpsacme-v01.api.letsencrypt.org C:\web\cert domain.com"
```

Also you must specify a new path to the folder with certificates in your `httpd-vhosts.conf`.

**NOTE:** Do not forget to uncomment `LoadModule ssl_module modules/mod_ssl.so` in `Apache24\conf\httpd.conf` file. You also need to add `Listen 443` or `Listen 80 443`. If you use this guide, **check that the all paths are correct** for your case.