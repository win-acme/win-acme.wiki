Installation plugins are formally coming to v1.9.8, but already exist conceptually in current versions. They are responsible for making the necessary changes to your application(s) after creating or renewing a certificate. Currently there are two of these plugins.

## IIS
Create or update bindings in IIS 
- Existing https bindings in *any* site that are linked to the previous certificate are updated to use the new certificate.
- All existing https bindings in *target* site whose hostnames match with the new certificate are updated to use the new certificate. This happens even if they are using certificates issued by other authorities. If you want to prevent that from happening use the `--excludebindings` switch.
- If no existing https binding can be found, a new binding is created in the target website. It will use port 443 unless a different one is specified with the `--sslport` switch.

## Manual
Run external script, as described [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).