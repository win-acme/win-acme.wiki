### Overview

You can run an install script directly from the client after the certificate is generated.

### How to Use

You just need to append 1 or 2 arguments to the client when you run it in unattended mode.

```
  --installation manual   Trigger script installer plugin 

  --script                Full path to the script for installation

  --scriptparameters      Command line parameters provided to the script
```

`--script` is needed to use a script. You just need to put in the location of the script you want to run.

```
--script C:\Scripts\Install_LetsEncrypt.bat
```

`--scriptparameters ` accepts a string to format the available parameters. If you don't specify it, no parameters are sent to your script. The string would look like this `"{0} {2}"` if you wanted the first parameter and the third (it's zero based).

Let's put it all together now

```
letsencrypt.exe --manualhost domain.com --webroot C:\sites\domain.com\ --script C:\scripts\certinstall.bat --scriptparameters "{0} {2}"
```

The parameters passed to your script would look like this

```
domain.com C:\Users\leuser\AppData\Roaming\letsencrypt-win-simple\httpsacme-v01.api.letsencrypt.org\domain.com-all.pfx
```

If you need to put double quotes around your parameters you just have to escape them `"{0} \"{2}\""`

If you want to add in your own parameters into it you can

```
"myparam1 {0} myparam2 myparam3 {1} myparam4:{2}"
```

### Available Script Parameters

```
{0} - Name of the renewal
{1} - The .pfx password as specified in the settings.config file
{2} - Full path of the .pfx file
{3} - Certificate Store name (specified in settings.config or command line during creation)
{4} - FriendlyName of the generated certificate
{5} - Thumbprint of the generated certificate
{6} - Central SSL Store path (specified on command line during creation)
```