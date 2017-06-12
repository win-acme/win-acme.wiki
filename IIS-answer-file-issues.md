### Overview
letsencrypt-win-simple creates a temporary file in your website that contains a token string, this is called the answer file. LetsEncrypt then tries to contact that URL to make sure you have control of it. If IIS isn't serving the file up correctly then it won't be found and you'll get an error message like the ones below.

### Error messages

```
The ACME server was probably unable to reach {your domain}/.well-known/acme-challenge/{token}
```

```
Check in a browser to see if the answer file is being served correctly.
Authorize failed: This could be caused by IIS not being setup to handle extensionless static files.
Here's how to fix that:
1.In IIS manager goto Site/ Server->Handler Mappings->View Ordered List
2.Move the StaticFile mapping above the ExtensionlessUrlHandler mappings. (like this http://i.stack.imgur.com/nkvrL.png)
3.If you need to make changes to your web.config file, update the one at ...web_config.xml
```
Screenshot from above: http://i.stack.imgur.com/nkvrL.png:

![Move StaticFile mapping](http://i.stack.imgur.com/nkvrL.png)

``` 
The requested content appears to be script and will not be served by the static file handler. 
```

``` 
The page you are requesting cannot be served because of the extension configuration. 
If the page is a script, add a handler. If the file should be downloaded, add a MIME map. 
```

### Testing

You should be able to copy the answer file URL from the console window (highlight with mouse, then press Enter to copy) and paste into a browser window to see if it is working. It is easiest to use a browser on the server (if available), most websites turn off real error reporting for remote requests and only display a basic message with no real detail. If the answer file is being served correctly, you will see the token text displayed.

### Fix: Moving the StaticFile mapping
Following the **Move the StaticFile mapping** instructions above is one of the easiest things to try. This will work for in some situations, but some sites (MVC, ASP .NET Core) require that mapping to stay as it is, in which case see web.config fix below.

### Fix: Edit the web_config.xml file
When letsencrypt-win-simple runs, it creates the .well-known/acme-challenge directory and puts a token file in there. It should also copy web_config.xml in there renamed to web.config. This means that this folder will have it's own settings and you don't need to change the mappings for your whole site.

**Note** At the time of writing the Manual mode doesn't copy over the web.config file, you'll have to do it manually.

There is a [web.config wiki page](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config) that details different web.config settings to work in different scenarios.

### Fix: Make sure ASP .NET 4.5 is installed

Register with IIS using ``` aspnet_regiis.exe -i ``` as per [this stackoverflow question](https://stackoverflow.com/questions/3762287/script-not-served-by-static-file-handler-on-iis7-5)  

On newer versions of Windows Server ``` aspnet_regiis.exe ``` is not available, so you need to add it via [Add roles and features](https://docs.microsoft.com/en-us/iis/get-started/whats-new-in-iis-8/iis-80-using-aspnet-35-and-aspnet-45) or by running ```dism /online /enable-feature /featurename:IIS-ASPNET45```([Microsoft article](https://support.microsoft.com/pt-br/help/2736284/how-to-install-asp.net-4.5-on-windows-8-and-windows-server-2012))

### Fix: check the connection - LetsEncrypt needs to be able to fetch the answer file
If you are running your site behind a firewall (on an intranet perhaps), or from a local machine using hosts file changes, then it's likely LetsEncrypt can't access the file from their servers. In which case they can't authenticate your access to the site and grant the certificate.

DNS may need IPv4 and IPv6 mappings as per [this issue](https://github.com/Lone-Coder/letsencrypt-win-simple/issues/418#issuecomment-306616967).