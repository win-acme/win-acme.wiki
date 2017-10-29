# These steps are _optional_

Version 1.9.5 and later store information in system-wide folders and registry locations by default, but still support reading user-specific configuration data. As such it is backwards compatible with 1.9.4 and earlier.

# Registry

- Export the key `HKEY_CURRENT_USER\Software\letsencrypt-win-simple`
- Delete the key 
- Open the .reg file with your favorite text editor
- Replace `HKEY_CURRENT_USER` for`HKEY_LOCAL_MACHINE` and save it
- Import the .reg file

# File system

Move the folder `%APPDATA%\letsencrypt-win-simple` to `%PROGRAMDATA%\letsencrypt-win-simple` (make sure the original is deleted).

# Scheduled task

Should be changed to run as `SYSTEM`. Running under a specific user does not seem to work if the task is running without a password specified.