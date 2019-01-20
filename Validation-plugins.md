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
- Optionally add web.config that fixes some common configuration issues ([[details|web.config]]).
- Unattended `[--validationmode http-01] [--validation filesystem] [--validationsiteid x] [--webroot c:\httpdocs\]`

### FTP(S)
- Upload file to a (secure) FTP server
- Optionally add web.config to the same path that fixes common configuration issues ([[details|web.config]]).
- Unattended `[--validationmode http-01] --validation ftp --webroot ftps://x/ --username admin --password ******`

### SFTP
- Upload file to a SSH FTP server
- Optionally add web.config to the same path that fixes common configuration issues ([[details|web.config]]).
- Unattended `[--validationmode http-01] --validation sftp --webroot sftp://x/ --username admin --password ******`

### WebDav
- Upload verification file to WebDav path
- Optionally add web.config to the same path that fixes common configuration issues ([[details|web.config]]).
- Unattended `[--validationmode http-01] --validation webdav --webroot \\x --username user --password ******`

## DNS-01 validation
Add a specified TXT record to the hosts' DNS.

###

### acme-dns
Use an [[acme-dns|https://github.com/joohoi/acme-dns]] server to handle the validation records. The plugin will ask you to choose an endpoint to use. For testing the `https://auth.acme-dns.io/` endpoint is useful, but it is a security concern. As the readme of that project clearly states: "You are encouraged to run your own acme-dns instance."

### Manual
The client will show the record that is supposed to be created on screen and it will have to be created manually by whatever means necessary. Obviously not good for unattended operation but it might be a stop gap.

### Script
Run external program/script to create and update records.
- One create script should be provided that accepts four parameters.
     1. `create` (fixed value)
     2. Hostname that's being validated
     3. Name of the TXT record to create
     4. Content of the TXT record to create
- One delete script should be provided that accepts three parameters.
     1. `delete` (fixed value)
     2. Hostname that's being validated
     3. Name of the TXT record to delete
- Unattended `--validationmode dns-01 --dnscreatescript C:\create-dns.bat --dnsdeletescript C:\delete-dns.bat --validation dnsscript`

### Azure
Create the record in Azure. Since version 2.0 this plugin has been split off into a seperate download.
- Documented separately [[here|Azure-DNS-validation]].
- Unattended `--validation azure --validationmode dns-01 --azuretenantid x --azureclientid x --azuresecret ****** --azuresubscriptionid x --azureresourcegroupname x`

## TLS-ALPN-01 validation
Not supported as of yet.

## TLS-SNI-01 validation
Not supported anymore due to security issues.

## PROOFOFPOSSESSION-01 validation
Provide direct cryptographic evidence that you have access to a previously signed private key. Unsupported as of yet.