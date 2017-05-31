## Overview

The program sets up one scheduled task on the server to run daily at 9am.

The action on the task is `letsencrypt.exe --renew -- baseuri "https://acme-v01.api.letsencrypt.org/"`

The `--renew` task looks up the registry key:

`HKEY_CURRENT_USER\Software\letsencrypt-win-simple\https://acme-v01.api.letsencrypt.org/\Renewals` 

for the list of certificates it should try to renew, and based on the dates they will be renewed if necessary.

## "Run whether user is logged on or not" fix

There can be a potential issue with the task scheduler options, that the task is initially configured to "run only when user is logged on", and so will fail to run every day unless you're logged in, generating errors as a result.

The fix:

1. Open your Task Scheduler
2. Click on the "Task Scheduler Library" entry on the tree on the left panel of the window
3. Select your "letsencrypt-win-simple..." task
4. On the bottom-right panel of the window, click "Properties".
5. Towards the bottom of the new window, select the option "Run whether user is logged on or not".

    This screen is where you can also change under which user account the command runs.

    You can also change the time of day/how often the task runs under the "Triggers" tab.

    If you want to change the location of the executable, or the command-line parameters under which it runs, then you can do that under the "Actions" tab.

6. Click OK


Thanks to [Landale](https://github.com/Landale) for the [workaround](https://github.com/Lone-Coder/letsencrypt-win-simple/issues/42)

## Compile in Release Mode

If you make any changes to the code, make sure you compile in Release mode (not Debug mode). Debug mode always ends with "Press enter to continue." and this will cause your scheduled task to never complete. Release mode doesn't do this and the task will finish as expected.