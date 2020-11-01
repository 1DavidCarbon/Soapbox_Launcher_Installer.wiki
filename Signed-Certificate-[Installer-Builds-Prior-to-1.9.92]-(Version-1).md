# Digitally Signed Certificate

The certificate I used is a self-signed certificate and would have to be manually added to the Windows Certificate Store under Trusted Root Certification. But isn't necessary to do.

If you want to check who is on the root authority you can use the following URLS:
- <del>https://crl.soapboxraceworld.ml/soapbox-race-world/data/</del> `Suspended Domain`
- <del>https://crl.davidcarbon.ml/soapbox-race-world/data/</del>
- <del>https://sbrw-crl.davidcarbon.dev/soapbox-race-world/data/</del> `Updated Format`
- <del>https://crl-sbrw.davidcarbon.download/soapbox-race-world/data/</del>
- https://davidcarbon-sbrw.gitlab.io/certificate/certificate-authority/soapbox-race-world/data/

Hopefully this can get adopted in some form but I bet someone would say that this is a real stupid idea ¯\_(ツ)_/¯

To manually create the certificate just visit the link here:
- <del>https://sbrw-crl.davidcarbon.dev/soapbox-race-world/SBRW_CA.txt</del>
- https://davidcarbon-sbrw.gitlab.io/certificate/certificate-authority/soapbox-race-world/SBRW_CA.txt

## Images of the C.A. and publisher in action
![Publisher Name](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher.PNG)

![Who issued the CA](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER.PNG)
![Is CA Vaild](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER%20STATUS.PNG)
![What CA Branch is Issueie from](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUED%20USER%20BRANCH.PNG)
![Main CA](https://raw.githubusercontent.com/1DavidCarbon/Soapbox_Launcher_Installer/beta/Code%20Signed%20CA/SBRW%20Verified%20Publisher%20ISSUER.PNG)

### What happens if I do install CA as Trusted Root?
First thing is first is security the database that hosts all of the Certificates are offline and manually generated. This ensures that if someone where to get a hold of a CA from someone else for example if RiderzNight CA Keys were to be stolen then the issuer would be able to revoke their CA and any apps signed after the reported incident.

### *Example CA*
* Soapbox Race World C.A.
  - DavidCarbon
  - RiderzNight
  - MeTonaTOR
  - heyitsleo

Head CA would now added RiderzNight Certificate in the database as its no longer valid.

* Soapbox Race World C.A.
  - DavidCarbon
  - MeTonaTOR
  - heyitsleo