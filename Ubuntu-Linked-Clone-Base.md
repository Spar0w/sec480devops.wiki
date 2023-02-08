## Ubuntu Linked Clone Base

* Create a [[[New Virtual Machine](https://github.com/Spar0w/sec480devops/wiki/ESXI-Install-and-Connfiguration#new-virtual-machine)]] for Ubuntu Server with default settings on the installation
	* Make a user called "rangeuser" for default use
	* Install the SSH server
	* Disable IPv6
		```bash
		sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1  
		sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1  
		sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
		```
	- Run the following https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh on the server. 
	- Shutdown and detach the CD drive
	 * Create a snapshot called base
