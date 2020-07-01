Command monitoring client
=========

This role provides local terminal and Metasploit command logging.  It also forwards the logs to MAN using Reliable Event Logging Protocol (RELP). See the command-monitoring-collector role for more information.

Requirements
------------

* Bash
* Metasploit

Role Variables
--------------

* `training_name` Name of the training definition used for sorting logs on the central server. Can contain only alphanumerical characters.
* `kypo_global_sandbox_allocation_unit_id` Sandbox ID dynamically generated in KYPO.
* `kypo_global_openstack_stack_id` Sandbox pool ID dynamically generated in KYPO.
* `priv_drop_to_syslog` boolean what user to drop syslog to (default keeps root)
* `syslog_usr` Owner of the syslog file.
* `syslog_grp` Owner group of the syslog file.

Example Playbook
----------------


    - hosts: attacker, client, server # List of devices to gather input from.
      become: true
      vars:
          training_name: "alpha2020may" # Change this to the name of your training. Can contain only alphanumerical characters.
          priv_drop_to_syslog: true
      roles:
        - role: rsysloging-client

License
-------

MIT
