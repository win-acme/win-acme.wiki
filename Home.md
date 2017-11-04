# letsencrypt-win-simple (LEWS)
> A simple ACME Client for Windows

This is a CLI client for [ACME](https://en.wikipedia.org/wiki/Automated_Certificate_Management_Environment) protocol servers built in native .NET that aims to be as simple as possible to use. It is built on top of the [ACMESharp library](https://github.com/ebekker/letsencrypt-win/) and supports different ways to discover potential targets, validate your ownership of the domain(s) and install the resulting certificate.

## Basic Usage

Get the [latest release](https://github.com/Lone-Coder/letsencrypt-win-simple/releases), unzip to a permanent location and run it from the command line. 

You choose which sites you want and letsencrypt-win-simple will get the certificate from [letsencrypt.org](https://letsencrypt.org/), install it, configure IIS and set up an automatic task to renew it.

[more >](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Basic-Usage)

## Advanced Usage

If it doesn't work straight out of the box, you might need to run some extra options.

[more >](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Advanced-Usage)

## Issues and workarounds

Details on issues other users have found and solved, with workarounds where possible. We'll continue to update this section with info from the [repository issues page](https://github.com/Lone-Coder/letsencrypt-win-simple/issues)

[more >](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Issues-and-workarounds)

## Development

Developer-level information for working on this project.

[more >](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Development)

## Support

If you run into trouble please open an issue at https://github.com/Lone-Coder/letsencrypt-win-simple/issues