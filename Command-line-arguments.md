## Overview
Here are all of the command line arguments the program accepts.

To see some use cases, head to [[How to Run|How-to-Run]]

To see how to use a custom install script see [[here|Install-Script]].

NOTE: Arguments are saved for each site so the same arguments apply when renewed. If you don't want an argument to apply to multiple sites, then run the program multiple times.

NOTE: Arguments document as such: `--foo [--bar baz|qux]` mean that `--foo` is only applicable when `--bar` is set to `baz` or `qux`.

## Arguments for basic operation
```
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

  --forcerenewal              Force renewal on all scheduled certificates
                              when used together with --renew. Otherwise just
                              bypasses the certificate cache on new certificate
                              requests.

```
## Arguments for unattended creation of new certificates
### Target ([[guide|Target-Plugins]])
```
  --plugin                    Specify which target plugin to choose, bypassing the main 
                              menu and triggering unattended mode.

  --siteid                    [--plugin iissite|iissites|iisbinding] 
                              Specify identifier of the site that the plugin should 
                              create  the target from. For the iissites plugin this 
                              may be a comma separated list.

  --commonname                [--plugin iissite|iissites|manual] Specify the common name
                              of the certificate that should be requested for the target.

  --excludebindings           [--plugin iissite|iissites] 
                              Exclude bindings from being included in the certificate. 
                              This may be a comma separated  list.

  --hidehttps                 Hide sites that have existing HTTPS bindings.

  --manualhost                [--plugin manual|iisbinding] 
                              A host name to manually get a certificate for. For the 
                              manual plugin this may be a comma separated list.

  --manualtargetisiis         [--plugin manual] 
                              Is the target of the manual host an IIS website?
```
### Validation ([[guide|Validation-Plugins]])
```
  --validation                Specify which validation plugin to run. If none is 
                              specified, FileSystem validation will be chosen as the 
                              default.

  --validationmode            Specify which validation mode to run. Defaults to http-01.

  --webroot                   [--validationmode http-01 --validation filesystem] 
                              A web root for the manual host name for validation.

  --validationport            [--validationmode http-01 --validation selfhosting] 
                              Port to use for listening to http-01 validation requests. 
                              Defaults to 80. Note that this can only be altered with NAT, 
                              the external port will always be 80 as per ACME specs.

  --validationsiteid          [--validationmode http-01 --validation filesystem|iis] 
                              Specify site to use for handling validation requests. 
                              Defaults to --siteid.

  --warmup                    [--validationmode http-01] 
                              Warm up websites before attempting HTTP authorization.

  --username                  [--validationmode http-01 --validation ftp|webdav] 
                              Username for FTP(S)/WebDav server.

  --password                  [--validationmode http-01 --validation ftp|webdav] 
                              Password for FTP(S)/WebDav server.

  --azuretenantid             [--validationmode dns-01 --validation azure] 
                              Tenant ID to login into Microsoft Azure.

  --azureclientid             [--validationmode dns-01 --validation azure] 
                              Client ID to login into Microsoft Azure.

  --azuresecret               [--validationmode dns-01 --validation azure]
                              Secret to login into Microsoft Azure.

  --azuresubscriptionid       [--validationmode dns-01 --validation azure]     
                              Subscription ID to login into Microsoft Azure DNS.

  --azureresourcegroupname    [--validationmode dns-01 --validation azure]     
                              The name of the resource group within Microsoft Azure DNS.

  --dnscreatescript           [--validationmode dns-01 --validation dnsscript] 
                              Path to script to create TXT record. Parameters passed 
                              are the host name, record name and desired content.

  --dnsdeletescript           [--validationmode dns-01 --validation dnsscript] 
                              Path to script to remove TXT record. Parameters passed 
                              are the host name and record name.
```
### Store ([[guide|Store-Plugins]])
```
  --keepexisting              While renewing, do not remove the previous certificate.

  --centralsslstore           When using this setting, certificate files are stored 
                              to the CCS and IIS bindings are configured to reflect that.

  --certificatestore          This setting can be used to target a specific Certificate 
                              Store for a renewal.

```
### Installation ([[guide|Installation-Plugins]])
```
  --installation              Specify which installation plugins to use. This may be a 
                              comma separated list.

  --installationsiteid        [--installation iis] 
                              Specify site to install new bindings to. 
                              Defaults to --siteid.

  --sslport                   [--installation iis] 
                              Port to use for creating new HTTPS bindings (default 443).

  --sslipaddress              [--installation iis] 
                              IP to use for creating new HTTPS bindings (default *).

  --script                    [--installation manual] 
                              Path to script to run after retrieving the certificate.

  --scriptparameters          [--installation manual] 
                              Parameters for the script to run after retrieving the 
                              certificate.

```
### Other
```
  --cancel                    Cancels existing scheduled renewal as specified by the 
                              target parameters.

  --closeonfinish             Close the application when complete. Overrules behaviour 
                              of --test, otherwise not needed.

  --notaskscheduler           Do not create (or offer to update) the scheduled task.

  --usedefaulttaskuser        Avoid the question about specifying the task scheduler 
                              user, as such defaulting to the SYSTEM account.

```

### First time runs
```
  --accepttos                 Accept the ACME terms of service.

  --emailaddress              Email address to use by ACME for renewal fail notices.
```