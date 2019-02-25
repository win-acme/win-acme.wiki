# How to generate a Certificate for Microsoft Remote Desktop Servers

## Running the Client

Assuming you've a simple all in one Remote Desktop Server setup you've to import the certificate into the IIS site and additionally configure it in the RD Listener and RD Gateway. For IIS the standard plugin is used, for RDListener/RDGateway the included PSRDSCerts.bat script is used.

### Unattended, without Central SSL (Tested on Windows Server 2008 R2)

`wacs.exe --target iissite --siteid 1  --installation iis,script --script "Scripts\PSRDSCerts.bat" --scriptparameters "{CertThumbprint}"`