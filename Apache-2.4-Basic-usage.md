# To create a certificate using letsencrypt-win-simple for Apache servers, follow these steps:

### 1. Run administrator prompt (start, search cmd, right click > run as administrator)
### 2. Browse to your lets encrypt directory and type the following:

`C:\letsencrypt> letsencrypt.exe --baseuri https://acme-v01.api.letsencrypt.org --plugin manual --manualhost www.domainname.com --webroot "C:\htdocs\www\mywebsiteroot"`
     
### 3. Then you get a lot of thingies that are running(see sample output below)
```
 [INFO] Let's Encrypt Windows Simple (LEWS)
 [INFO] Software version 198.4.6605.15190 (RELEASE)
 [INFO] IIS not detected
 [INFO] ACME Server https://acme-v01.api.letsencrypt.org
 [INFO] Please report issues at https://github.com/Lone-Coder/letsencrypt-win-simple

 [INFO] Running in Unattended mode
 [INFO] Plugin Manual generated target [Manual] [1 binding - www.domainname.com]
 [INFO] Authorize identifier: www.domainname.com
 [INFO] Authorizing www.domainname.com using http-01 validation (FileSystem)
 [INFO] Answer should now be browsable at http://www.domainname.com/.well-known/acme-challenge/6u6NbnLxhDMbj6u1yjMg35AOvxNe1WQl7DP8-QCps_w
 [INFO] Authorization result: valid
 [INFO] Requesting certificate www.domainname.com 2018/2/12 5:25:05 PM
 [INFO] Saving certificate to C:\ProgramData\letsencrypt-win-simple\httpsacme-v01.api.letsencrypt.org
 [INFO] Installing certificate in the certificate store
 [INFO] Adding certificate www.domainname.com 2018/2/12 5:25:05 PM to store My
 [INFO] Adding Task Scheduler entry with the following settings
 [INFO] - Name letsencrypt-win-simple httpsacme-v01.api.letsencrypt.org
 [INFO] - Path C:\letsencrypt
 [INFO] - Command letsencrypt.exe --renew --baseuri "https://acme-v01.api.letsencrypt.org"
 [INFO] - Start at 09:00:00
 [INFO] - Time limit 02:00:00
 [INFO] Adding renewal for www.domainname.com
 [INFO] Next renewal scheduled at 2018/4/8 9:25:10 AM 
```

### 4. When it asks you if you wish to replace the existing task type yes.
### 5. Answer no on the other two questions.

By running it this way the central certificate store will be updated so --renew will know all the domains and can do it's thing

### And finally step 6:
To use certificates obtained with the help of LEWS with the Apache 2.4 server, you need to make settings in `Apache24\conf\extra\httpd-vhosts.conf` file; you could also make these changes in the `\Apache24\conf\extra\httpd-ssl.conf` file as well instead if you so wish:
```
Define CERTROOT "C:/ProgramData/letsencrypt-win-simple/httpsacme-v01.api.letsencrypt.org"
Define SITEROOT "C:/htdocs/www"
....
<VirtualHost *:443>
    ServerName www.domainname.com
    DocumentRoot "${SITEROOT}/mywebsiteroot"
....
    SSLEngine on
    SSLCertificateFile "${CERTROOT}/www.domainname.com-chain.pem"
    SSLCertificateKeyFile "${CERTROOT}/www.domainname.com-key.pem"
</VirtualHost>
```
Obviously replace `www.domainname.com` with your actual domain name or IP address if that's what you signed up with and your siteroot to where your hosting your files at and certroot, just copy whatever is spat out from the cmd prompt when you created the certificate file, in my case it was under the programdata folder in C:\.

**Note:** For XAMPP users, you don't need the `/mywebsiteroot` at the end after `"${SITEROOT}"` so it should just read as: `DocumentRoot "${SITEROOT}"` for that one line or else (at least according to my case), would result in an object not found 404 error when you visit your domain page. 

Also, according to apache standards, backslash means escaping characters so if you wanted to use backslash as a way for defining directories, then you're supposed to use another one so it looks like `C:\\XAMPP\\Apache\\somestuff` but apparently the developers have modded it so that it doesn't really matter if you double slash or not or use forward slash instead of a single back slash - they all work the same regardless, at least as of version 3.2.2 of XAMPP...

### Addendum
If you want to use your own folder to store certificates, you can use this cmd script is for copying (for example, with name `installcert.cmd`):
```
@echo off
if "%~1" == "" exit
if not exist "%2" md "%2" >nul
set certlist=%3-chain.pem,%3-key.pem
echo Script running...
for %%a in (%certlist%) do copy /y "%ProgramData%\letsencrypt-win-simple\%1\%%a" "%2\" >nul && echo. [INFO] Install %%a to Certificate Store in %2... OK || echo. [WARN] Install certificate %%a fieled!
echo. [INFO] Restarting service...
C:\Apache24\bin\httpd.exe -k restart
echo. [INFO] Service restarted.
echo. [INFO] Script finished.
```
This script is called with parameters:
`LEWSuriDirectory CertFolder DomainName`

For example:
```
letsencrypt.exe --baseuri https://acme-v01.api.letsencrypt.org --plugin manual --manualhost www.domainname.com --webroot "C:\htdocs\www\mywebsiteroot" --validationmode http-01 --validation filesystem --script "installcert.cmd" --scriptparameters "httpsacme-v01.api.letsencrypt.org C:\cert www.domainname.com"
```

Also you must specify a new path to the folder with certificates in your `httpd-vhosts.conf`.

**NOTE:** Do not forget to uncomment `LoadModule ssl_module modules/mod_ssl.so` in `Apache24\conf\httpd.conf` file if it's not already uncommented. You also need to add `Listen 443` or `Listen 80 443`. If you use this guide, **check that the all paths are correct** for your case.

Reference: https://github.com/Lone-Coder/win-acme/issues/738