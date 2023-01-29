*** DNS Configuration via SSH
    * Add a network ID and file entry for the primary zone (created during forest install)
    
    #+BEGIN_SRC powershell
         Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”
    #+END_SRC
    
    * Add an A record
    
    #+BEGIN_SRC powershell
        Add-DnsServerResourceRecordA -Name "NAME" -ZoneName "ZONE" -AllowUpdateAny -IPv4Address "IPADDR" 
    #+END_SRC
    
    * Add a PTR record
    
    #+BEGIN_SRC powershell
         Add-DnsServerResourceRecordPtr -Name "LASTOCTET" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "DOMAIN"
    #+END_SRC
    
    * Removing a Record
    
    #+BEGIN_SRC powershell
         #This will remove a PTR record for 10.0.17.3 that points to "vcenter.sam.local"
         Remove-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType "PTR" -Name "3" -RecordData "vcenter.sam.local"
    #+END_SRC