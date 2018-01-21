A validation plugin is responsible for providing the ACME server with proof that you own the hostnames that you want to create a certificate for. The [ACME v1 protocol](https://tools.ietf.org/html/draft-ietf-acme-acme-08) has different challenge types, most of whom are supported by Let's Encrypt and LEWS.

## HTTP-01 validation
Serve an answer file with specific content on a specific http url (port 80 only). Plugins that implement this are listed in order of reliability.

### Self-hosting (recommended)
- Self-host verification files
- Unattended `[--validationmode http-01] --validation selfhosting`

### IIS
- Create temporary application in IIS
- Avoids all common configuration issues
- Unattended `[--validationmode http-01] --validation iis [--validationsiteid x]`

### File system
- Save file on local (network) path
- Optionally add web.config that fixes some common configuration issues ([details](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config)).
- Unattended `[--validationmode http-01] [--validation filesystem] [--validationsiteid x] [--webroot c:\httpdocs\]`

### FTP(S)
- Upload file to a (secure) FTP server
- Optionally add web.config to the same path that fixes common configuration issues ([details](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config)).
- Unattended `[--validationmode http-01] --validation ftp --webroot ftps://x/ --username admin --password ******`

### WebDav
- Upload verification file to WebDav path
- Optionally add web.config to the same path that fixes common configuration issues ([details](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config)).
- Unattended `[--validationmode http-01] --validation webdav --webroot \\x --username user --password ******`

## DNS-01 validation
Add a specified TXT record to the hosts' DNS.

### Azure
- Create the record in Azure.
- Documented seperately [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Azure-DNS-validation).
- Unattended `--validation azure --validationmode dns-01 --azuretenantid x --azureclientid x --azuresecret ****** --azuresubscriptionid x --azureresourcegroupname x`

### Script
- Run external program/script to create and update records.
- One create script should be provided that accepts three parameters.
     1. Hostname that's being validated
     2. Name of the TXT record to create
     3. Content of the TXT record to create
- One delete script should be provided that accepts two parameters.
     1. Hostname that's being validated
     2. Name of the TXT record to delete
- Unattended `--validationmode dns-01 --dnscreatescript C:\create-dns.bat --dnsdeletescript C:\delete-dns.bat --validation script`

## TLS-SNI-01 validation
**TLS-SNI-01 is deprecated due to security concerns and cannot be used anymore for new registrations and certificates.** It added a specific self-signed certificate binding (port 443 only). This required Windows 2012 or higher. 

### IIS
- Use IIS as endpoint
- Unattended `--validation iis --validationmode tls-sni-01 [--validationsiteid x]`

## PROOFOFPOSSESSION-01 validation
Provide direct cryptographic evidence that you have access to a previously signed private key. Unsupported as of yet.