### Overview

See this page for detailed instructions how to [Create a SAN certificate for Microsoft Exchange 2016, 2013 & 2010](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Create-a-SAN-certificate-for-Microsoft-Exchange-2016,-2013-&-2010).

A SAN certificate is an option for IIS 7.5 and lower if you only have one IP address, it will create one certificate for multiple domains.

However it should be noted that only one domain will be used in the certificate's **Issued to** field (the first one you choose) and _**all**_ domains will be visible in the certificate's **Subject Alternative Name** field (so anyone viewing the certificate will be able to see all the sites you've included).

Run `letsencrypt.exe --san`

You will be shown a list of all sites in IIS. (If any are missing, you might need to check their existing bindings. Sites with just a https binding won't show until you add a normal http one).

Choose `S` to generate a single SAN certificate for multiple sites.

You can then either choose `S` again for all sites, or list the site IDs you want with comma separation. Remember the first ID will be the domain in the **Issued to** field, so pick that one first, then list the others.

The tool will then create and install the certificate.

You may be prompted to replace the renewal task if there's one in place already. This isn't really necessary, the action of the task doesn't change, and it runs daily at 9am anyway. It will undo your **Run whether user is logged on or not** setting, so generally choose `N` for this.

You can then also specify the user the task will run as, as per normal.

