## PowerCLI Setup

- Install Ansible Packages
```bash
sudo apt install sshpass python3-paramiko git  
sudo apt-add-repository ppa:ansible/ansible  
sudo apt update  
sudo apt install ansible  
ansible --version

cat >> ~/.ansible.cfg << EOF  
[defaults]  
host_key_checking = false  
EOF
```

- Install PowerCLI Packages
```bash
sudo snap install powershell --classic
pwsh
```
- Install PowerCLI Libraries
```powershell
Install-Module VMware.PowerCLI -Scope CurrentUser  
Get-Module VMware.PowerCLI -ListAvailable  
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore  
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

- Connect to vCenter:
```powershell
$vcenter="vcenter.sam.local"
Connect-VIServer -server $vcenter
```
