## Editing RAM and CPUs in PowerCLI

Editing the hardware of a VM is easy with the `Set-VM` cmdlet offered by PowerCLI. You need to verify that the VM is off and then you can edit the details as follows:

```powershell
$vm | Set-VM -MemoryGB $Ram
$vm | Set-VM -NumCpu $CPU
```

## Splunk Install and Configuration with Ansible

Splunk is both annoying and easy to install. To do so, you can go to the downloads page ([Splunk Enterprise Free Trial | Splunk](https://www.splunk.com/en_us/download/splunk-enterprise.html)) to download Splunk Enterprise for on-prem installation. This can be achieved in Ansible with these tasks:

```yaml
  - name: splunk download
    copy: src=inventory/files/splunk.deb dest=/tmp/splunk.deb

  - name: splunk install
    apt: deb=/tmp/splunk.deb
    become: yes
```

Have the Splunk Enterprise package on your Ansible deployment server for the transfer. Now, after this installation, we need to configure a few things so the server doesn't immedietly blow up upon start up. We'll need to create an admin user and change some storage settings. This first part can be done by creating a `user-seed.conf` file in the `$SPLUNK_HOME/etc/system/local/` directory. The conf file looks like this:

```conf
[user_info]
USERNAME = admin
PASSWORD = changeme
```

This will allow the admin user to be created upon the first boot of the server. This can be transfered to the server via Ansible with the following task:

```yaml
  - name: add admin user
    copy: src=inventory/files/user-seed.conf dest=/opt/splunk/etc/system/local/user-seed.conf
    become: yes
    
  - name: change user-seed perms
    file:
      path: /opt/splunk/etc/system/local/user-seed.conf
      owner: splunk
      group: splunk
    become: yes
```

This will both transfer the file to the server as well as configure the permissions for said file. 

From there, we'll want to start Splunk:
```yaml
  - name: start splunk
    shell: /opt/splunk/bin/splunk start --accept-license --answer-yes --auto-ports --no-prompt
    become: yes
```

From here, the server will boot up, but (if our VM's storage is low), we'll get a number of errors and wont really be able to anything. To get around this, we can modify a file on the server to change the minimum free space of the server. This file is the `server.conf` file located at `/opt/splunk/etc/system/local`. We'll add the following stanza to fix our issues:

```conf
[diskUsage]
minFreeSpace = 1MB
```

We can do this with Ansible with the following task:

```yaml
  - name: fix storage complaint
    blockinfile:
      path: /opt/splunk/etc/system/local/server.conf
      block: |
        [diskUsage]
        minFreeSpace = 1MB
    become: yes
```

After this is done, we can enable the server to start at boot by running `./splunk enable boot-start`.

Again, Ansible:

```yaml
  - name: splunk init script
    shell: /opt/splunk/bin/splunk enable boot-start
    become: yes
```

Next, we'll set up the port to recieve data from our universal forwarders (UFs). This can also be done via the command line with `splunk enable listen 9997`. An important thing here is that we don't want to be prompted for anything as we want to automate this. You can add the lines `-auth admin:changeme`  so that all you need to do is run the command. 

Ansible:
```yaml
  - name: configure listening
    shell: /opt/splunk/bin/splunk enable listen 9997 -auth admin:changeme
    become: yes
```

Then, restart the machine or just restart the Splunk process.

## Splunk Universal Forwarder Installation/Configuration

Splunk has a few types of forwarders, but what we will be using is a Universal Forwarder (UF). This installation is pretty automated by itself, but we need to do a few things to properly set it up. 

First things first is to download it to you Anisble deployer. The link is here: 
[Download Universal Forwarder for Remote Data Collection | Splunk](https://www.splunk.com/en_us/download/universal-forwarder.html). Once it is on the Ansible deployer, we can copy it over to the target server and install it. This can be done with the following Ansible tasks:

```yaml
  - name: copy deb over
    copy: src=inventory/files/uf.deb dest=/tmp/uf.deb

  - name: install uf
    apt: deb=/tmp/uf.deb
    become: yes
```

Just like we did with the Splunk server, we need to copy over the `user-seed.conf` file so that the UF has a user to auth things with. Once the UF has a user, we can chown the `/opt/splunkforwarder` directory to `splunk:splunk`.  This can all be done with the following tasks:

```yaml
- name: add admin user
    copy: src=inventory/files/user-seed.conf dest=/opt/splunkforwarder/etc/system/local/user-seed.conf
    become: yes
    
  - name: change user-seed perms
    file:
      path: /opt/splunkforwarder/etc/system/local/user-seed.conf
      owner: splunk
      group: splunk
    become: yes

  - name: chown dir
    shell: chown -R splunk /opt/splunkforwarder
    become: yes
```

Now, we can actually start the UF and configure it. After starting the UF, we need to add the forward-server (Splunk server) as well as set the logs to monitor. This can be done with the following Ansible tasks:

```yaml
  - name: start uf
    shell: /opt/splunkforwarder/bin/splunk start --accept-license --answer-yes --no-prompt
    become: yes

  - name: configure
    shell: /opt/splunkforwarder/bin/splunk add forward-server 10.0.5.40:9997 -auth admin:changeme
    become: yes
    
  - name: monitor
    shell: /opt/splunkforwarder/bin/splunk add monitor /var/log -auth admin:changeme
    become: yes
```

Running these Ansible playbooks, we'll have both a Splunk server and some UFs sending data to it.