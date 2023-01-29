*** Forest Configuration via SSH    
    * From here, we'll use our Xubuntu machine to configure our forest
    * ssh using the Administrator account so that we can execute the following commands
    * First, install `AD-Domain-Services`:
    
    #+BEGIN_SRC powershell
        Add-WindowsFeature AD-Domain-Services
    #+END_SRC
    
    * Install a Forest with DNS:
    
    #+BEGIN_SRC powershell
        Install-ADDSForest -DomainName sam.local -InstallDNS
    #+END_SRC
    
         The above command will prompt for a password and warn you that the machine will reboot
         
         The machine will also take a little bit to reboot
        
    * Set a domain admin user
    
     #+BEGIN_SRC powershell
        New-ADUser -Name sam-adm -AccountPassword(Read-Host -AsSecureString AccountPassword)`
        | Enable-ADAccount
        
        #Give them Domain Admin
        Add-ADGroupMember -Identity "Domain Admins" -Members sam-adm
    #+END_SRC
    