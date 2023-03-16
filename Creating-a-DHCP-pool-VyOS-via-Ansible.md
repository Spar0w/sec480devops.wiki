
Using the following command, we can create a DHCP pool on VyOS
```
set service dhcp-server shared-network-name <name> subnet <subnet> range <n> start <address>
```

This is the command for it, but what if we want to do it via ansible? Ansible has some VyOS commands built into it. The following playbook will do:

```yaml
  - name: configure vyos dhcp

    vyos_config:

      save: yes

      lines:

      - set service dhcp-server global-parameters 'local-address {{ lan_ip }};'

      - set service dhcp-server shared-network-name {{ shared_network }} authoritative

      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} default-router '{{ lan_ip }}'

      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} name-server '{{ dhcp_name_server }}'

      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} lease '86400'

      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} range {{ shared_network }}-POOL start '10.0.5.75'

      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} range {{ shared_network }}-POOL stop '10.0.5.125'
```

This does all the commands that we need to configure the DHCP server on VyOS via Ansible.