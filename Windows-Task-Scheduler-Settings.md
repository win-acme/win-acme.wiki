## Overview

The program sets up one scheduled task on the server to run daily at 9am.

The action on the task is `letsencrypt.exe --renew --baseuri "https://acme-v01.api.letsencrypt.org/"`

The `--renew` task looks up the registry key `HKEY_LOCAL_MACHINE\Software\letsencrypt-win-simple\https://acme-v01.api.letsencrypt.org/\Renewals` for the list of certificates it should try to renew, and based on the dates they will be renewed if necessary.