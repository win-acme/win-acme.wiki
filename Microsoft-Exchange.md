# How to generate a SAN Certificate for Exchange 2016, 2013 & 2010

## Limitations

Before I go any further, I should mention some limitations of Let's Encrypt. The big one is that they don’t support wildcard certificates. They absolutely will not issue a cert for *.domain.com. However, they do support SAN certificates, which is the suggested type of cert for Exchange anyway.

In Exchange 2016, 2013 and 2010 the suggested namespaces you’ll need to wotry about for a basic cert for OWA and Outlook would be:

- autodiscover.domain.com  
- mail.domain.com  

For my lab, I want to concentrate on a SAN cert that handles just those two names and nothing else. Let's Encrypt only allows up to 100 SANs on a certificate, so be aware of that limitation if you’re planning a very complicated Exchange deployment.

Let's Encrypt also has some limits on certificates, you can only generate 20 certificates for a given domain per 7 days. A SAN certificate counts as 1 certificate even if you have 100 subdomains of domain.com on it. You may run into this limit if you have issues with generating and installing your certificate.

If your exchange environment isn't live yet, or if you can take an outage, you should run the client with the `--test` argument in addition to the others. That won't count against your limits, but it doesn't generate a trusted certificate. So you will get certificate warnings.

## Namespace Planning

There are a number of articles out there these days that talk about this. I’m a big fan of [Ross Smith IV’s article](http://blogs.technet.com/b/exchange/archive/2015/10/06/namespace-planning-in-exchange-2016.aspx) and also [this article](http://exchangeserverpro.com/exchange-server-2016-client-access-namespace-configuration/) by Paul Cunningham, a Microsoft MVP.

For a lab environment, setting your URLs so that all of them point to mail.domain.com with the additional autodiscover.domain.com names will make your life much easier. Just having only two SANs will make your certificate requests and DNS settings less complex.

For a more detailed tutorial on this, Gareth does a great job with this [article](https://supertekboy.com/2015/09/22/install-exchange-2016-in-your-lab-part-5/).
Anyway, if you’ve followed my advice, you only need a certificate for mail.domain.com and autodiscover.domain.com. If you’re planning something else, please use the above to make sure those other domains are added as SANs when you create your certificate request. Especially if you’re planning to have regional URLs in the bound model described by Ross Smith IV.

## Running the Client

Choose the domains that you want to generate the certificate for. Note that these have to be FQDNs, accessible through the public DNS system on port 80. That means no internal server names or domain suffixes. You can specify a maximum of 100 domains in a certificate.

Assumptions made in this example
- We want to generate the certificate for three domains
   - mail.example.com
   - webmail.example.com
   - autodiscover.example.com
- mail.example.com will be the primary domain, hence we put it first
- OWA is running in the Default Web Site of IIS with SiteId 1.
- We want to enable the certificate for SMTP and IMAP

### Unattended, without Central SSL

`letsencrypt.exe --plugin manual --manualhost mail.example.com,webmail.example.com,autodiscover.example.com --validation selfhosting --installation iis,manual --installationsiteid 1 --script "./Scripts/PSScript.bat" --scriptparameters "./Scripts/ImportExchange.ps1 {5} IIS,SMTP,IMAP 1"`

### Unattended, with Central SSL

`letsencrypt.exe --plugin manual --manualhost mail.example.com,webmail.example.com,autodiscover.example.com --validation selfhosting --centralsslstore C:\Central_SSL\ --installation iis,manual --installationsiteid 1 --script "./Scripts/PSScript.bat" --scriptparameters "./Scripts/ImportExchange.ps1 {5} IIS,SMTP,IMAP 1 "mail.example.com" C:\Central_SSL\"`

### Interactive

- Create certificate with advanced options
- Manually input host names
- [http-01] Self-host verification files
- Create or update https bindings in IIS
- Would you like to add another installer step? (y/n): Y
- Run a custom script
- Would you like to add another installer step? (y/n): N
- Choose site to create new bindings: Default Web Site (or where ever OWA is at)
- Enter the path to the script that you want to run after renewal: ./Scripts/PSScript.bat
- Enter the parameter format string for the script: ./Scripts/ImportExchange.ps1 {5} IIS,SMTP,IMAP 1

## Verification
To make sure all is working properly, I’d encourage you to use the [Microsoft's Remote Connectivity Analyzer](https://testconnectivity.microsoft.com/). The Autodiscover and ActiveSync Autodiscover tests are really useful for testing this out. With Outlook 2016 requiring the use of [Autodiscover to connect to Exchange](http://blogs.technet.com/b/exchange/archive/2015/11/19/outlook-2016-what-exchange-admins-need-to-know.aspx), verifying that this works properly is an important step is making sure your environment is setup correctly.

## References
Assign Certificates to exchange services: https://technet.microsoft.com/en-us/library/dd351257%28v=exchg.160%29.aspx
Import Certificates into exchange: https://technet.microsoft.com/en-us/library/bb124424(v=exchg.160).aspx
Add MIME Type: https://support.microsoft.com/en-us/kb/326965