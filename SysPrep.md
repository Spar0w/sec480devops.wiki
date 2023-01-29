*** SysPrep
    * Download the system prep script from the GMCyber Github
        * Copy paste is disabled unfortunetly so we can download and install it via powershell
        * Link: https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1
     * Edit the script to uncomment the New-LocalUser command and the two lines above it
     * Comment out the last two lines which would set the machine to high performance
        * Not needed for a server, but might be for a workstation
     * Run `Unblock-File .\wp.ps1` to unblock the file so it can run
     * Set the execution policy with `Set-ExecutionPolicy RemoteSigned`
     * Run the script. This will take care of sysprepping the machine too
        * Will need to set the password to a strong one so that there are no issues promoting the machien to a DC
     * The script will fail either because SysPrep is already running or the XML file is botched. We'll reboot anyways
     * Close the SysPrep program and open up the script
     * Copy and run line 13 of the script. This will run SysPrep itself without running the rest of the script
     * The script will turn the machine off once it is done. 
     * When the machine is off, we can remove the CDROM, take a snapshot calling it base