### Overview
SNI (Server name Indication) support was added in IIS 8. It allows you to have multiple HTTPS certificates on the same IP address. Without it, you can only use a single SSL certificate per IP address.

### Options
If you want to have SSL for multiple sites with multiple domains with IIS 7.5 & lower all binded to the same IP address your choices are to 

1. [Generate a SAN certificate](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Create-a-SAN-certificate) (supported in V 1.9 +) for all domains you host up to a maximum of 100 domains (that's the  maximum Let's Encrypt will currently support)

2. Upgrade to IIS 8 +

3. Another option is a wildcard SSL certificate, but that only works for subdomains and Let's Encrypt does not support them [yet](https://letsencrypt.org/2017/07/06/wildcard-certificates-coming-jan-2018.html).

### .NET Requirements
.NET version 4.6.1 is minimum system requirement, which means the program can run on Windows Server 2008 R2 SP1 or above.