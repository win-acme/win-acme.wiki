A target plugin is responsible for providing information about a (potential) certificate to the rest of the program. Its primary purpose is to determine which hostnames should be included, but can also provide extra information such as a filesystem path or SiteId.

The following target plugins are currently available.

## IIS binding
- Single binding of an IIS site
- Automatically updates webroot path
- Unattended `--plugin iisbinding --manualhost example.com [--siteid 1]`

## IIS site
- SAN certificate for all bindings of an IIS site
- Automatically updates webroot path
- Automatically adds/removes host names based on bindings
- Unattended `--plugin iissite --siteid 1 [--excludebindings example.com]`

## IIS sites
- SAN certificate for all bindings of multiple IIS sites
- Automatically updates webroot paths
- Automatically adds/removes host names based on bindings
- Unattended `--plugin iissites --siteid 1,2,3 [--excludebindings example.com]`

## Manual
- Manually input host name(s)
- Unattended `--plugin manual --manualhost a.example.com,b.example.com`