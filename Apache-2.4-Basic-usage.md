This is a very basic setup instruction to get certificates under apache 2.4.   
No files are copied, everything is left in the default location
There are mayor improvements possible, but this works to get it up and running, and to teach you where goes what in what process.

To install a certificate for your domain, perform the following steps

1. Run administrator prompt (start, search cmd, right click > run as administrator)
2. browse to your lets encrypt directory

        C:\letsencrypt> letsencrypt --plugin manual --manual wwww.domainname.com --webroot C:\htdocs\www\mywebsiteroot

3. Then you get a lot of thingies that are running(see sample output below)
4. When it asks you if you wish to replace the existing task type yes.
5. Answer no on the other two questions.

By running it this way the central certificate store will be updated so ```--renew``` will know all the domains and can do it's thing

6. Now, because it doesn't know apache, you'll have to add this in your C:\pathtoapache\conf\extra\httpd-vhosts.conf
replace `123.123.123.123` with your ip if you have multiple ips, or replace with `*:433` for all ip's you listen to

```
<VirtualHost 123.123.123.123:443>
     ServerName domain.com
    ServerAlias *.domain.com
    DocumentRoot "C:\htdocs\www\mywebsiteroot"
	SSLEngine on
	SSLCertificateFile "C:/Users/Tschallacka/AppData/Roaming/letsencrypt-win-simple/httpsacme-v01.api.letsencrypt.org/www.domain.com-crt.pem"
    SSLCertificateKeyFile "C:/Users/Tschallacka/AppData/Roaming/letsencrypt-win-simple/httpsacme-v01.api.letsencrypt.org/www.domain.com.pem"
    SSLCertificateChainFile "C:/Users/Tschallacka/AppData/Roaming/letsencrypt-win-simple/httpsacme-v01.api.letsencrypt.org/\ca-0A0141420000015385736A0B85ECA708-crt.pem"
</VirtualHost>

```


The one with the SSLCertificateChainFile with the numbers pem(ca-0A0141420000015385736A0B85ECA708-crt.pem)
will always be the same for all domains.

All you need to change is the `domain.com.pem` and `domain.com-crt.pem` to point to the correct files(and point it of course to your user directory, or wherever you store the certificates)

   *6.5. Optional. Copy over the files to a directory where you store certificates, and point the above paths to that directory.*

7. Go to start > search > type `services.msc` select the apache service and click restart.

Sample output of the process

> [INFO] Let's Encrypt (Simple Windows ACME Client)
> [INFO] version 1.9.4.39529 (RELEASE)
> [INFO] Please report issues at https://github.com/Lone-Coder/letsencrypt-win-sim
> ple
> 
> [INFO] Renewal period: 60
> [INFO] Certificate store: WebHosting
> [INFO] ACME Server: https://acme-v01.api.letsencrypt.org/
> [INFO] Authorizing identifier www.domain.com using http-01 challenge
> [INFO] Answer should now be browsable at http://www.domain.com/.well-kno
> wn/acme-challenge/AJh5j40m-dWSxZNvJrkV0RgA0RfmnrXPneeNKbe6JoY
> [INFO] Authorization result: valid
> [INFO] Requesting certificate: www.domain.com
> [INFO] Saving certificate to C:\Users\Tschallacka\AppData\Roaming\letsencryp
> t-win-simple\httpsacme-v01.api.letsencrypt.org\www.domain.com-crt.der
> [INFO] Saving issuer certificate to C:\Users\Tschallacka\AppData\Roaming\let
> sencrypt-win-simple\httpsacme-v01.api.letsencrypt.org\ca-0A0141420000015385736A0
> B85ECA708-crt.pem
> [INFO] Saving certificate to C:\Users\Tschallacka\AppData\Roaming\letsencryp
> t-win-simple\httpsacme-v01.api.letsencrypt.org\www.domain.com-all.pfx
> [INFO] Installing Non-Central SSL Certificate in the certificate store
> [INFO] Installing Non-Central SSL Certificate in server software
> [WARN] Unable to configure server software.
> [INFO] Removing Certificate from Store X509Certificate2 {Archived=False, Extensi
> ons=[X509KeyUsageExtension {KeyUsages=KeyEncipherment, DigitalSignature, Critica
> l=True, Oid=Oid {Value="2.5.29.15", FriendlyName="Key Usage"}, RawData=System.By
> te[]}, X509EnhancedKeyUsageExtension {EnhancedKeyUsages=[Oid {Value="1.3.6.1.5.5
> .7.3.1", FriendlyName="Server Authentication"}, Oid {Value="1.3.6.1.5.5.7.3.2",
> FriendlyName="Client Authentication"}], Critical=False, Oid=Oid {Value="2.5.29.3
> 7", FriendlyName="Enhanced Key Usage"}, RawData=System.Byte[]}, X509BasicConstra
> intsExtension {CertificateAuthority=False, HasPathLengthConstraint=False, PathLe
> ngthConstraint=0, Critical=True, Oid=Oid {Value="2.5.29.19", FriendlyName="Basic
>  Constraints"}, RawData=System.Byte[]}, X509SubjectKeyIdentifierExtension {Subje
> ctKeyIdentifier="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", Critical=False, Oid=
> Oid {Value="2.5.29.14", FriendlyName="Subject Key Identifier"}, RawData=System.B
> yte[]}, X509Extension {Critical=False, Oid=Oid {Value="2.5.29.35", FriendlyName=
> "Authority Key Identifier"}, RawData=System.Byte[]}, X509Extension {Critical=Fal
> se, Oid=Oid {Value="1.3.6.1.5.5.7.1.1", FriendlyName="Authority Information Acce
> ss"}, RawData=System.Byte[]}, X509Extension {Critical=False, Oid=Oid {Value="2.5
> .29.17", FriendlyName="Subject Alternative Name"}, RawData=System.Byte[]}, X509E
> xtension {Critical=False, Oid=Oid {Value="2.5.29.32", FriendlyName="Certificate
> Policies"}, RawData=System.Byte[]}], FriendlyName="www.domain.com 2018-2
> -7 1:50:48 ", IssuerName=X500DistinguishedName {Name="CN=Let's Encrypt Authority
>  X3, O=Let's Encrypt, C=US", Oid=Oid {Value=null, FriendlyName=null}, RawData=Sy
> stem.Byte[]}, NotAfter=05/08/2018 13:50:47, NotBefore=02/07/2018 12:50:47, HasPr
> ivateKey=True, PrivateKey=RSACryptoServiceProvider {PublicOnly=False, CspKeyCont
> ainerInfo=CspKeyContainerInfo {MachineKeyStore=True, ProviderName="Microsoft Enh
> anced Cryptographic Provider v1.0", ProviderType=1, KeyContainerName="{xxxxxxxxxxxxxxx}", UniqueKeyContainerName="xxxxxxxxxxxxxxx
> a0a6e3d_cc72deb5-3053-4a2e-ad31-e708134ea6a2", KeyNumber=Exchange, Exportable=Tr
> ue, HardwareDevice=False, Removable=False, Accessible=True, Protected=False, Cry
> ptoKeySecurity=CryptoKeySecurity {AccessRightType=System.Security.AccessControl.
> CryptoKeyRights, AccessRuleType=System.Security.AccessControl.CryptoKeyAccessRul
> e, AuditRuleType=System.Security.AccessControl.CryptoKeyAuditRule, AreAccessRule
> sProtected=False, AreAuditRulesProtected=False, AreAccessRulesCanonical=True, Ar
> eAuditRulesCanonical=True}, RandomlyGenerated=False}, KeySize=2048, KeyExchangeA
> lgorithm="RSA-PKCS1-KeyEx", SignatureAlgorithm="http://www.w3.org/2000/09/xmldsi
> g#rsa-sha1", PersistKeyInCsp=True, LegalKeySizes=[KeySizes {MinSize=384, MaxSize
> =16384, SkipSize=8}]}, PublicKey=PublicKey {Key=RSACryptoServiceProvider {Public
> Only=True, CspKeyContainerInfo=CspKeyContainerInfo {MachineKeyStore=False, Provi
> derName=null, ProviderType=24, KeyContainerName=null, UniqueKeyContainerName="",
>  KeyNumber=Exchange, Exportable="The property accessor threw an exception: Crypt
> ographicException", HardwareDevice=False, Removable=False, Accessible=False, Pro
> tected=False, CryptoKeySecurity=CryptoKeySecurity {AccessRightType=System.Securi
> ty.AccessControl.CryptoKeyRights, AccessRuleType=System.Security.AccessControl.C
> ryptoKeyAccessRule, AuditRuleType=System.Security.AccessControl.CryptoKeyAuditRu
> le, AreAccessRulesProtected=False, AreAuditRulesProtected=True, AreAccessRulesCa
> nonical=True, AreAuditRulesCanonical=True}, RandomlyGenerated=True}, KeySize=204
> 8, KeyExchangeAlgorithm="RSA-PKCS1-KeyEx", SignatureAlgorithm="http://www.w3.org
> /2000/09/xmldsig#rsa-sha1", PersistKeyInCsp=False, LegalKeySizes=[KeySizes {MinS
> ize=384, MaxSize=16384, SkipSize=8}]}, Oid=Oid {Value="1.2.840.113549.1.1.1", Fr
> iendlyName="RSA"}, EncodedKeyValue=AsnEncodedData {Oid=Oid {Value="1.2.840.11354
> 9.1.1.1", FriendlyName="RSA"}, RawData=System.Byte[]}, EncodedParameters=AsnEnco
> dedData {Oid=Oid {Value="1.2.840.113549.1.1.1", FriendlyName="RSA"}, RawData=Sys
> tem.Byte[]}}, RawData="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx... (1299 bytes)", Serial
> Number="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", SubjectName=X500DistinguishedName
>  {Name="CN=www.domain.com", Oid=Oid {Value=null, FriendlyName=null}, Raw
> Data=System.Byte[]}, SignatureAlgorithm=Oid {Value="1.2.840.113549.1.1.11", Frie
> ndlyName="sha256RSA"}, Thumbprint="xxxxxxxxxxxxxxxxx", Ve
> rsion=3, Handle=IntPtr {}, Issuer="CN=Let's Encrypt Authority X3, O=Let's Encryp
> t, C=US", Subject="CN=www.domain.com"}
> [INFO] Closing Certificate Store
> [INFO] Adding renewal for [Manual] www.domain.com [@ C:\htdocs\www\mywebsiteroot]
> 
>  Do you want to replace the existing task? (y/n): -- yes
> 
> [INFO] Deleting existing task letsencrypt-win-simple httpsacme-v01.api.letsencry
> pt.org from Windows Task Scheduler.
> [INFO] Creating task letsencrypt-win-simple httpsacme-v01.api.letsencrypt.org wi
> th Windows Task scheduler at 9am every day.
> 
>  Do you want to specify the user the task will run as? (y/n): -- no
> 
> [INFO] Renewal scheduled [Manual] www.domain.com [@ C:\htdocs\www\mywebsiteroot] - renew after 8-4-2018
> 
>  Would you like to start again? (y/n): -- no

