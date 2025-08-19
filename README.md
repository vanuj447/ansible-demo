Ansible Quick Start Guide

This guide covers installing Ansible, creating inventory, testing connectivity, running ad-hoc commands, and executing playbooks.

---

1. Installing Ansible (Ubuntu)

* Update and install prerequisites:

  ```bash
  sudo apt update
  sudo apt install -y software-properties-common
  ```
* Add Ansible PPA and install:

  ```bash
  sudo add-apt-repository --yes --update ppa:ansible/ansible
  sudo apt install -y ansible
  ansible --version
  ```

---

2. Creating Inventory File

* Create `inventory.ini`:

  ```ini
  [webservers]
  192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
  192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

  [dbservers]
  192.168.1.20 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
  ```

---

3. Testing Connectivity

* Ping all hosts:

  ```bash
  ansible -i inventory.ini all -m ping
  ```
* Ping a group:

  ```bash
  ansible -i inventory.ini webservers -m ping
  ```
* Ping a single host:

  ```bash
  ansible -i inventory.ini 192.168.1.10 -m ping
  ```
* Ping single host in a group:

  ```bash
  ansible -i inventory.ini webservers -l 192.168.1.11 -m ping
  ```

---

4. Basic Ad-Hoc Commands

* Run shell command on group:

  ```bash
  ansible -i inventory.ini webservers -m shell -a "uptime"
  ```
* Check disk usage:

  ```bash
  ansible -i inventory.ini all -m shell -a "df -h"
  ```
* Gather system facts:

  ```bash
  ansible -i inventory.ini all -m setup
  ```

---

5. Running Playbooks

* Run playbook:

  ```bash
  ansible-playbook -i inventory.ini playbook.yml
  ```
* Syntax check:

  ```bash
  ansible-playbook -i inventory.ini playbook.yml --syntax-check
  ```
* Dry run (check changes):

  ```bash
  ansible-playbook -i inventory.ini playbook.yml --check
  ```

---

6. Useful Commands

* List all hosts in a group:

  ```bash
  ansible -i inventory.ini webservers --list-hosts
  ```
* Test a single host within a group:

  ```bash
  ansible -i inventory.ini webservers -l 192.168.1.10 -m ping
  ```
* Enable verbose output:

  ```bash
  ansible-playbook -i inventory.ini playbook.yml -vvv
  ```

---
