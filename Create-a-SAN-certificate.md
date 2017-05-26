### Overview

A SAN certificate is one certificate that covers multiple domains, i.e. www.example.com and mysite.org. These are commonly used with Microsoft Exchange and can be used on IIS 7.5 and lower (which doesn't support SNI) if you can't get a new IP address for each binding.

### Microsoft Exchange

See this page for detailed instructions how to [Create a SAN certificate for Microsoft Exchange 2016, 2013 & 2010](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Create-a-SAN-certificate-for-Microsoft-Exchange-2016,-2013-&-2010).

### Caveats!

It should be noted that only one domain will be used in the certificate's **Issued to** field (specified as the first Site ID you choose in the steps below). So if you create a SAN for www.example.com and mysite.org, people visiting and checking the certificate on mysite.org will see it was issued to www.example.com.

_**All**_ domains will be visible in the certificate's **Subject Alternative Name** field. So anyone viewing the certificate will be able to see all the sites included.

### Steps to create a SAN certificate

Run `letsencrypt.exe --san`

You will be shown a list of all sites in IIS. (If any are missing, you might need to check their existing bindings. Sites with just a https binding won't show until you add a normal http one).

Choose `S` to generate a single SAN certificate for multiple sites.

You can then either choose `S` again for all sites, or list the site IDs you want with comma separation. Remember the first ID will be the domain in the **Issued to** field, so pick that one first, then list the others.

The tool will then create and install the certificate.

You may be prompted to replace the renewal task if there's one in place already. This isn't really necessary, the action of the task doesn't change, and it runs daily at 9am anyway. It will undo your **Run whether user is logged on or not** setting, so generally choose `N` for this.

You can then also specify the user the task will run as, as per normal.

