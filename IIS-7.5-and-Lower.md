### Overview
SNI (Server Name Indication) support was added in IIS 8. It allows you to have multiple HTTPS certificates on the same IP address. Without it, you can only use a single SSL certificate per IP address.

### Options
If you want to have SSL for multiple sites with multiple domains with IIS 7.5 or lower all binded to the same IP address your choices are:
1. [[Generate a SAN certificate|Create-a-SAN-certificate]] (supported in v1.9+) for all domains you host up to a maximum of 100 domains (that's the maximum Let's Encrypt will currently support)
2. Upgrade to IIS 8+
3. Another option is a wildcard SSL certificate, but that only works with DNS validation.

### .NET Requirements
.NET version 4.7.2 is minimum system requirement, which means the program can run on Windows Server 2008 R2 SP1 or above.