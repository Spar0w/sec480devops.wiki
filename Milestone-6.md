## Network Information

Getting the assigned IP address of a specific VM is more complicated than it may seem. Getting the Mac Address and Network Name are as easy as reading the parameters of the network adapter like so:

```powershell
$($vm | Get-NetworkAdapter).MacAddress
$($vm | Get-NetworkAdapter).NetworkName
```

The IP address is a little bit more confounded and can be done by reading the `VMGuest` object rather than just the VM itself. It makes sense, but it's annoying to figure out.

```powershell
$vm | Get-VMGuest | Select VM, @{N="IP Address";E={$_.IPAddress[0]}}, @{N="MAC";E={"$mac"}}, @{N="Network Adapter";E={"$netadp"}}

```

The above pipeline will format our output in a pretty way so that all our network information is aligned next to each other. 

## Assigning a Network Adapter

The following pipeline will do what we want. 

```powershell
Get-VM -Name $VMName | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $Network
```

With the $VMName being the name of the VM, piped into `Get-NetworkAdapter` to get the NetworkAdapter object from the VM, and then that is passed to `Set-NetworkAdapter` to then set that VM's network adapter to the new one defined in `Network`


## Ansible Inventory

In order to do anything in Ansible, we'll need to have an inventory. Here is an example for a VyOS machine:

```txt
[vyos]
10.0.17.103 hostname=fw-blue1 mac=00:50:56:ac:4e:eb wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
```

The above denotes a machine named `vyos` with some stored variables in key:value format. There is also an ansible specific variable `ansible_python_interpreter` which tells ansible where the python interpreter is. 

With this, we can attempt a ping with the following:

```bash
ansible vyos -m ping -i inventory/fw-blue1-vars.txt  --user vyos --ask-pass
```
This will complete an ansible ping with our variables. It will attempt to complete an SSH connection with the `--user` parameter and ask the user for the SSH password for said user.

## Ansible Playbook

An ansible playbook is a YML file that tells the ansible engine what needs to be done on the machine. We can move files, complete shell commands, hash passwords -- basically any thing we want. Here is an example:

```yml
#configure bluex-fw
- name: vyos network config
  hosts: vyos
  vars_prompt:
  - name: password
    prompt: Enter your new VyOS password
    private: true
  tasks:
    - name: set the password hash fact
      set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template:
        src: files/config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -c "/usr/bin/sleep 5 && /usr/sbin/shutdown -r now" &
```

In this playbook, we change the password of the VyOS machine using a password hash that is generated dynamically by ansible. After, we load a pre-made config file to VyOS to use as it's new config file, set the mode, the owner, and the group. After, we run a reboot. 

This playbook can be run with the following:

```bash
ansible-playbook -i inventory/fw-blue1-vars.txt --user vyos --ask-pass inventory/vyos-config.yml
```

With the file paths changed dependign on where you are running this file from.
