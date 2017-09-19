## Overview
Here are all of the command line arguments the program accepts.

To see some use cases, head to [How to Run](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)

To see how to use a custom install script with the Manual, FTP, or WebDav plugin see [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).

NOTE: Arguments are saved for each site so the same arguments apply when renewed. If you don't want an argument to apply to multiple sites, then run the program multiple times.

## Arguments for basic operation
```
  --warmup                    Warm up websites before attempting HTTP authorization

  --baseuri                   The address of the ACME server to use. 
                              (Default: https://acme-v01.api.letsencrypt.org/) 

  --test                      Overrides --baseuri setting to 
                              https://acme-staging.api.letsencrypt.org/ and enable
                              other testing behaviours in the program which may help 
                              with troubleshooting.

  --verbose                   Print additional log messages to console for 
                              troubleshooting.

  --help                      Display help screen.

  --version                   Display version information.

```

## Arguments for renewal
```
  --renew                     Check for scheduled renewals.

  --forcerenewal              Force renewal on all scheduled certificates.

  --keepexisting              While renewing, do not remove the old certificates.

```

## Arguments for plugins
```
  --script                    [--plugin manual] Path to script to run after 
                              retrieving the certificate.

  --scriptparameters          [--plugin manual] Parameters for the script to 
                              run after retrieving the certificate.
```

### Arguments for IIS plugin
```
  --hidehttps                 Hide sites that have existing HTTPS bindings

  --centralsslstore           When using this setting, certificate files 
                              are stored there instead of in the --configpath.
```

## Arguments for unattended use
```
  --plugin                    Specify which plugin to run, bypassing the main menu.
                              and triggering unattended mode. Main plugins are 'iissite'
                              and 'manual'.

  --manualhost                [--plugin manual] A host name to manually get a 
                              certificate for. This may be a comma separated list.

  --webroot                   [--plugin manual] (Default: %SystemDrive%\inetpub\wwwroot) 
                              A web root for the manual host name for authentication.

  --siteid                    [--plugin iissite|iissites] Specify identifier for which 
                              site a plugin should run. For the iissites plugin this 
                              may be a comma separated list.

  --excludebindings           [--plugin iissite|iissites] Exclude some bindings from 
                              being included in the certificate (comma separated).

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