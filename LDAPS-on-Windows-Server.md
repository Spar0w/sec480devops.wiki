* We'll want to first create an Enterprise Certificate Authority on the Windows Server
``` powershell
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName "dc1" -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 5
```
-  This may result in an error id of 0. This means that the role was installed successfully and we don't need to worry about it
* After this, reboot and LDAPS should be enabled