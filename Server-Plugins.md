# Server Plugins

Adding a new server type can be as easy as adding a subclass of [the Plugin class](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/Plugin.cs) to the project and implementing just two methods.

Server modules for lighttpd, apache, AWS, azure, etc. should be easily creatable. Pull requests are welcome for them.

## IIS Plugin 
[code](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/IISPlugin.cs)

Standard IIS plugin

## IIS Site Server Plugin 
[code](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/IISSiteServerPlugin.cs)

This plugin is designed to allow a user to select multiple sites for a single SAN certificate or to generate a single SAN certificate for the entire server.

Triggered by the `--san` switch

## Manual plugin 
[code](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/ManualPlugin.cs)

Generate a certificate manually

## WebDav plugin 
[code](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/WebDavPlugin.cs)

Generate a certificate via WebDav and install it manually

## FTP plugin 
[code](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/FTPPlugin.cs)

Generate a certificate via FTP/FTPS and install it manually

