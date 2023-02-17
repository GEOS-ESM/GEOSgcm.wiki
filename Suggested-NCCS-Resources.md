##  General user guide 

  https://www.nccs.nasa.gov/nccs-users/instructional/using-discover

##  Logging in to NCCS

  https://www.nccs.nasa.gov/nccs-users/instructional/logging-in 

### Suggested `.ssh/config` for NCCS

It is a good idea to follow the link above. Once you have, the following is a good sample `.ssh/config` file to use (change `<USERNAME>` to your username):
```
Host github.com
   ForwardX11 no

Host *
   ForwardX11 yes
   ForwardX11Trusted yes
   ForwardX11Timeout 500h
   ServerAliveInterval 30

Host login.nccs.nasa.gov
   User <USERNAME>
   ForwardX11 yes
   ForwardX11Trusted yes
   ForwardX11Timeout 500h
   ServerAliveInterval 30
   PKCS11Provider /usr/lib/ssh-keychain.dylib

host discover discover?? discover.nccs.nasa.gov dirac dirac.nccs.nasa.gov dataportal.nccs.nasa.gov adapt.nccs.nasa.gov
   User                <USERNAME>
   LogLevel            Quiet
   ProxyCommand        ssh -l <USERNAME> login.nccs.nasa.gov direct %h
   ForwardX11          yes
   ForwardX11Trusted   yes
   ForwardX11Timeout   500h
   Protocol            2
   ServerAliveInterval 30
   PKCS11Provider      /usr/lib/ssh-keychain.dylib
```

##  File System & Storage 

  https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/file-system-storage 

  The home directory at NCCS is backed up, but quite small. Indeed, it will not even hold a build of GEOSgcm. So, we recommend building doing most work in nobackup or other project directories. This page details how to see your current quota

  * https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/file-system-storage/show-quota

##  File Transfer 

  https://www.nccs.nasa.gov/nccs-users/instructional/using-discover/file-transfer 

##  Using SLURM (Discover’s job scheduler) 

  https://www.nccs.nasa.gov/nccs-users/instructional/using-slurm 

##  Running jobs (including interactive jobs) 

  https://www.nccs.nasa.gov/nccs-users/instructional/using-slurm/submit-jobs 

---

## Contact

For more information, you can contact either the NCCS Support at support_AT_nccs.nasa.gov or the SI Team at siteam_AT_gmao.gsfc.nasa.gov