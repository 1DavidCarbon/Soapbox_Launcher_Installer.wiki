# Digitally Signed Certificate

The certificate I used is a self-signed certificate and would have to be manually added to the Windows Certificate Store under Trusted Root Certification. But isn't necessary to do.

If you want to check and verify the installer (to check for tampering) please do the following:

Method 1:
- Check the Certificate that was used to sign the file
 - <del>https://sbrw-crl.davidcarbon.download/DavidCarbon_ca.crt</del>
 - https://davidcarbon.gitlab.io/certificate-authority/sbrw/DavidCarbon_CA.crt
  - This would always ensure that the installer version is not tampered

To manually create the certificate just visit the link here:
- <del>https://sbrw-crl.davidcarbon.dev/soapbox-race-world/DavidCarbon_ca.txt</del>
- https://davidcarbon.gitlab.io/certificate-authority/sbrw/DavidCarbon_CA.txt

Or go stright the Installer's CRT. to check and verify
- <del>https://sbrw-crl.davidcarbon.download/origin_ca.txt</del>
- https://davidcarbon.gitlab.io/certificate-authority/sbrw/origin_ca.txt
 - This method will require you the user to manually check the signatures by command line or application to check

Hopefully this can get adopted in some form but I bet someone would say that this is a real stupid idea ¯\_(ツ)_/¯

## Images of the C.A. and publisher in action
![Publisher Name](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher.PNG)

![Who issued the CA](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER.PNG)
![Is CA Vaild](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER%20STATUS.PNG)
![What CA Branch Issuer is From](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER%20BRANCH.PNG)
![Main CA](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUER.PNG)

### What happens if I do install CA as Trusted Root?
First thing is first is security the database that hosts all of the Certificates are offline and manually generated. This ensures that if someone where to get a hold of a CA from someone else for example if spideybro2 CA Keys were to be stolen, then the issuer would be able to revoke their CA and any apps signed after the reported incident will no longer be valid.

### *Example CA*
* DavidCarbon C.A.
  - Soapbox Race World Installer
  - spideybro2

Head CA would now changed spideybro2 to be revoked between a time window, rendering anymore code signing no longer valid.

* DavidCarbon C.A.
  - Soapbox Race World Installer