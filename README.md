Ansible role - KYPO Sandbox Logging Commands
=========

This role provides local terminal command logging.

## Supported OS 
The role supports the following operating systems.
 
 * Ubuntu 20.04
 * Debian 10
 * Kali Linux 2019.4

 Other operating systems haven't been tested yet and the role might not be working on them.


## Requirements

* Bash

* This role requires root access, so you either need to specify `become` directive as a global or while invoking the role.

    ```yml
    become: yes
    ```

* Also requires Ansible variables, therefore do not disable directive `gather_facts`. 

## Role parameters

No parameters

## Example

The simplest example of logging bash commands configuration.

```
  roles:
    - role: sandbox-logging-bash
      become: yes
```
