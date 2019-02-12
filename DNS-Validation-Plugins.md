Add a specified TXT record to the hosts' DNS.

# Built-in plugins

### acme-dns
- Use an [[acme-dns|https://github.com/joohoi/acme-dns]] server to handle the validation records. The plugin will ask you to choose an endpoint to use. For testing the `https://auth.acme-dns.io/` endpoint is useful, but it is a security concern. As the readme of that project clearly states: "You are encouraged to run your own acme-dns instance."
- Unattended: not supported.

### Manual
- The client will show the record that is supposed to be created on screen and it will have to be created manually by whatever means necessary. Obviously not good for unattended operation but it might be a stop gap.
- Unattended: not supported.

### Script
- Run external program/script to create and update records.
- One create script should be provided that accepts four parameters.
     1. `create` (fixed value)
     2. Hostname that's being validated
     3. Name of the TXT record to create
     4. Content of the TXT record to create
- One delete script should be provided that accepts three parameters.
     1. `delete` (fixed value)
     2. Hostname that's being validated
     3. Name of the TXT record to delete
     4. Content of the TXT record to create
- Unattended `--validationmode dns-01 --dnscreatescript C:\create-dns.bat --dnsdeletescript C:\delete-dns.bat --validation dnsscript`

A lot of good example scripts are available from the [POSH-ACME](https://github.com/rmbolger/Posh-ACME/tree/master/Posh-ACME/DnsPlugins) project.

# Bundled plugins

These plugins are offered as separate downloads, which have to be unpacked into the main program folder to able to use these. Note that after unpacking you will have to unblock them to be able to use them. You can do that from the Windows File Explorer by using the right mouse button and then checking the "Unblock" box on the General tab.

![image](https://user-images.githubusercontent.com/11052380/52658411-3c9b7200-2efb-11e9-8e1b-8421295336fe.png)

### Azure
- Create the record in Azure.
- Documented separately [[here|Azure-DNS-validation]].
- Unattended `--validation azure --validationmode dns-01 --azuretenantid x --azureclientid x --azuresecret ****** --azuresubscriptionid x --azureresourcegroupname x`

### Dreamhost
- Update record for [Dreamhost](https://www.dreamhost.com/)
- Unattended `--validation dreamhost --validationmode dns-01 --apikey xxx`