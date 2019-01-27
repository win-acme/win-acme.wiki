## Overview

The program sets up one scheduled task on the server to run daily at 9:00 in the morning, running under the `SYSTEM` account.

The action on the task is `wacs.exe --renew --baseuri "https://acme-v02.api.letsencrypt.org/"`

The `--renew` switch looks for files names `*.renewal.json` in the ConfigurationPath (which defaults to `%programdata%\win-acme\acme-v02.api.letsencrypt.org`) for the list of certificates it should try to renew, based on their last successful renewal and/or changes in the target.