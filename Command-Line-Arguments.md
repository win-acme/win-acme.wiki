## Overview
Here are all of the command line arguments the program accepts.

To see some use cases, head to [How to Run](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)

To see how to use a custom install script with the Manual, FTP, or WebDav plugin see [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).

NOTE: Arguments are saved for each site so the same arguments apply when renewed. If you don't want an argument to apply to multiple sites, then run the program multiple times.

## Arguments for basic operation
```
  --configpath                Path for saving configuration data. By default 
                              this will be the AppData folder.

  --san                       Enables mode for creating certificates with more 
                              than one DNS identifier.

  --warmup                    Warm up websites before attempting HTTP authorization

  --baseuri                   The address of the ACME server to use. 
                              (Default: https://acme-v01.api.letsencrypt.org/) 

  --proxy                     A web proxy address to use.

  --centralsslstore           When using this setting, certificate files 
                              are stored there instead of in the --configpath.

  --test                      Overrides --baseuri setting to 
                              https://acme-staging.api.letsencrypt.org/ and enable
                              other testing behaviours in the program which may help 
                              with troubleshooting.

  --help                      Display help screen.

  --version                   Display version information.

```

## Arguments for plugins
```
  --script                    A script for installation of non-IIS plugins.

  --scriptparameters          Parameters for the script for installation of 
                              non-IIS plugin.
```

### Arguments for Manual plugin
```
  --manualhost                A host name to manually get a certificate for. 
                              This may be a comma separated list if the
                              --san option is also specified.

  --webroot                   (Default: %SystemDrive%\inetpub\wwwroot) A web 
                              root for the manual host name for authentication.
```

### Arguments for IIS plugin
```
  --hidehttps                 Hide sites that have existing HTTPS bindings
```

### Arguments for DNS plugin
```
  --azuretenantid             Tenant ID to login into Microsoft Azure.

  --azureclientid             Client ID to login into Microsoft Azure.

  --azuresecret               Secret to login into Microsoft Azure.

  --azuresubscriptionid       Subscription ID to login into Microsoft Azure DNS.

  --azureresourcegroupname    The name of the resource group within Microsoft 
                              Azure DNS.
```

## Arguments for unattended use
```
  --plugin                    Specify which plugin to run, bypassing the main menu.

  --closeonfinish             Close the application when complete, avoiding the 
                              `Press any key to continue` and `Would you like to 
                              start again` messages.

  --notaskscheduler           Do not create (or offer to update) the scheduled task.

  --usedefaulttaskuser        Avoid the question about specifying the task scheduler 
                              user, as such defaulting to the current principal.
```

### Arguments for unattended ACME registration
```
  --accepttos                 Accept the ACME terms of service.

  --emailaddress              Email address to use by ACME for renewal fail notices.
```