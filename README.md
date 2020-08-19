Command monitoring client
=========

This role provides local terminal and Metasploit command logging.  It also forwards the logs to MAN using TCP. See the command-monitoring-collector role for more information.

Requirements
------------

* Bash
* Metasploit

Role parameters
--------------

* `clc_sandbox_name` Name of the training used for sorting logs on the central server. Can contain only alphanumerical characters.
* `clc_priv_drop_to_syslog` boolean what user to drop syslog to (default keeps root)
* `clc_man_ip` IP address of MAN
* `clc_pool_id` Sandbox pool ID dynamically generated in KYPO.
* `clc_sandbox_id` Sandbox ID dynamically generated in KYPO.
 

Example Playbook
----------------
```
- hosts:
      - routers
      - hosts
  become: true
  roles:
    - role: kypo-console-logging-client
      clc_sandbox_name: "{{ kypo_global_sandbox_name }}" # Change this to the name of your training. Can contain only alphanumerical characters.
      clc_priv_drop_to_syslog: true
      clc_man_ip: "{{ hostvars['man'].man_ip_address}}"
      clc_pool_id: "{{ kypo_global_pool_id }}"
      clc_sandbox_id: "{{kypo_global_sandbox_allocation_unit_id}}"

```


License
-------

MIT
