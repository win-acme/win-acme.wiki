# How to generate a Certificate for Microsoft Remote Desktop Servers

## Running the Client

Assuming you've a simple all in one Remote Desktop Server you've to import the certificate into the IIS site and additionally configure it in the RD Listener and RD Gateway.

`letsencrypt.exe --plugin iissite --siteid 1  --installation iis,manual --script "Scripts\PSRDSCerts.bat" --scriptparameters "{5}"`