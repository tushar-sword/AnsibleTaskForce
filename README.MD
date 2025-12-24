# Ansible Project - Getting Started with Configuration Management

A beginner-friendly project to understand Ansible fundamentals through a practical nginx installation task across multiple servers.

## Project Overview

This project demonstrates core Ansible concepts by automating nginx installation on multiple target servers using both ad-hoc commands and playbooks.

## Prerequisites

- AWS account with EC2 access
- Basic understanding of Linux commands
- SSH access to EC2 instances

## Setup Instructions

### 1. Create Ansible Control Node

Launch an Ubuntu EC2 instance on AWS to serve as your Ansible control node.

```bash
sudo apt update
sudo apt install ansible
ansible --version
```

### 2. Configure Passwordless SSH Authentication

**On Ansible Control Node:**
```bash
ssh-keygen
# Press Enter for all prompts to use defaults
cat ~/.ssh/id_rsa.pub
# Copy the entire public key output
```

**On Each Target Server:**
```bash
ssh-keygen
# Add the Ansible control node's public key
nano ~/.ssh/authorized_keys
# Paste the copied public key and save
```

**Test Connection:**
```bash
ssh <target-server-ip>
# Should connect without password prompt
```

## Ansible Concepts

### Ansible Server vs Target Servers

- **Ansible Server (Control Node)**: The machine where Ansible is installed and from which commands are executed
- **Target Servers (Managed Nodes)**: Remote servers that Ansible manages and configures

### Inventory File

Create an inventory file listing all target server IP addresses:

```ini
# Simple inventory
192.168.1.10
192.168.1.11
192.168.1.12

# Grouped inventory
[webServers]
192.168.1.10
192.168.1.11

[dbServers]
192.168.1.20
192.168.1.21
```

## Working with Ansible

### Ad-Hoc Commands

Quick, one-time commands for simple tasks:

```bash
# Create a file on all servers
ansible -i inventory all -m "shell" -a "touch devopsclass"

# Check CPU cores on all servers
ansible -i inventory all -m "shell" -a "nproc"

# Check disk space
ansible -i inventory all -m "shell" -a "df -h"

# Run command on specific group
ansible -i inventory webServers -m "shell" -a "touch testfile"
```

**Command Output:**
- Yellow = Success
- Red = Error occurred

### Ansible Playbooks

Playbooks are YAML files for complex, repeatable automation tasks.

#### FirstPlaybookDummy.yml (Learning Reference)

This file demonstrates YAML syntax with comments and alternative approaches for learning purposes. It shows different ways to accomplish the same task but is not meant to be executed.

#### MainPlaybook.yml (Working Playbook)

This is the actual working playbook used in the project:

```yaml
---
- name: Install & Start nginx
  hosts: all
  become: true

  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**Run the Playbook:**
```bash
# Basic execution
ansible-playbook -i inventory MainPlaybook.yml

# With verbose output (more details)
ansible-playbook -v -i inventory MainPlaybook.yml

# Maximum verbosity for debugging
ansible-playbook -vvv -i inventory MainPlaybook.yml
```

## Project Structure

```
ansible-project/
├── README.md
├── inventory
├── FirstPlaybookDummy.yml  # Learning reference with comments
└── MainPlaybook.yml         # Working playbook for execution
```

## Key Learnings

1. **Two Ways to Execute Tasks:**
   - Ad-hoc commands: Quick, one-time operations
   - Playbooks: Complex, repeatable automation

2. **Inventory Management:**
   - Simple list of IPs
   - Grouped servers for targeted operations

3. **Ansible Modules:**
   - `shell`: Execute shell commands
   - `apt`: Package management
   - `service`: Service management

## Documentation Resources

Don't memorize commands—understand concepts and refer to documentation:
- [Official Ansible Documentation](https://docs.ansible.com)
- [Ansible Module Index](https://docs.ansible.com/ansible/latest/collections/index_module.html)

## What's Next?

This project covers Ansible basics, but there's much more to explore:
- **Ansible Roles**: Organize playbooks for complex applications
- **Ansible Galaxy**: Share and reuse community roles
- **Advanced Playbooks**: Handlers, variables, templates, and conditionals

## Notes

- This is an introductory project, not complete Ansible mastery
- Single YAML files can't handle enterprise-level automation
- Future projects will explore Ansible Roles and Galaxy for production-grade automation

## Troubleshooting

- Ensure SSH connectivity before running commands
- Check inventory file syntax
- Use verbose mode (`-vvv`) for detailed error messages
- Verify sudo/root permissions on target servers

---

**Created for hands-on learning and understanding Ansible fundamentals by Tushar**