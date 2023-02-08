## Domain Join VCenter
- Login to VCenter > Go to the sandwich menu in the top left > Administration
- From here, got to *Single Sign On* and *Configuration*
- Click *Join AD*
- Type in the details to join the domain and then reboot VCenter
	- You can do this by SSHing into the VCenter box, entering a bash shell and `reboot`
 * While this is restarting, we need to make a new User and OU for a service account
	 * In Users and Computers, Create a OU structure of 480 - Accounts - Service
	 * Create a new user called *vcenterldap*. Give it a password that does not expire
* Next, you need to get the DC certificate. We'll do that on our xubuntu machine
```bash
openssl s_client --connect dc1.sam.local:636 -showcerts
```
* Log back into Vcenter and browse to *Single Sign On* and *Identity Provider*
* Add a new *Identity Source* 
	* User Active Directory Over LDAP
	* Fill in Details like so:
	  [[https://github.com/Spar0w/sec480devops/blob/main/Pasted%20image%2020230205103226.png]]

* When this is done, we can add permissions to our *vcenterldap* user that we just made
* Under *Single Sign On*, we can go to *Users and Groups*, *Groups* and then *Administrators*
* Here we can add our user that we made on our DC to the *Administrators* Group
* Now you can log out and log back in as that user.