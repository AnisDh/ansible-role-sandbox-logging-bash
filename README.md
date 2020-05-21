Rsyslogin client
=========

A brief description of the role goes here.

Requirements
------------

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
bash-user-monitoring
=========

Role responsible for logging user commands to syslog.
Commands are collected from Bash and Metasploit.

Role also uses Auditd tool to monitor access to files responsible for this funcionality.

Requirements
------------

`vars` that have to be set (see Example Playbook):

- `lmn` - LMN IP address
- `syslog_usr` - owner of the syslog file
- `syslog_grp` - owner group of the syslog file
- `priv_drop_to_syslog` - boolean what user to drop syslog to (default keeps root)

Role Variables
--------------

Variables for Auditd package, to be compatible on Debian and RHEL based systems (including Kali).

Dependencies
------------

No dependencies.

Example Playbook
----------------

    - hosts: all
      become: yes
      vars:
        lmn: 172.16.1.3
        syslog_usr: syslog
        syslog_grp: adm
        priv_drop_to_syslog: true
      roles:
         - bash-user-monitoring

License
-------

BSD
