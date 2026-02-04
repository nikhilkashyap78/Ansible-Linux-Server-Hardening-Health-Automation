# Ansible Linux Server Hardening & Health Automation

## Overview
This project automates baseline Linux server hardening and system health checks using Ansible.
It is designed to be idempotent, reusable, and cloud-ready.

## Features
- Creates a non-root admin user
- Disables root SSH login
- Installs essential system packages
- Performs disk health checks
- Generates per-host health reports locally

## Tech Stack
- Ansible
- Linux (Ubuntu)
- SSH

## How to Run
```bash
ansible-playbook site.yml
