*** Enable Remote Desktop via Powershell
   #+BEGIN_SRC powershell
        #Enable RDP
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0
        #Allow it through the firewall
        Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
   #+END_SRC