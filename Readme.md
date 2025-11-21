# Reset-Scripts

This repository contains ansible scripts that are to be used to install commonly used applications in case of a system switch or system reset
Currently the repository contains a single YAML file that shall install dependencies on a windows system running ansible
Please feel free to clone and modify the list as per your own convenience

## Requirements

Ansible does not run natively on Windows.  
To use these scripts on a Windows machine, you must run Ansible from one of the following:

1. Windows Subsystem for Linux (WSL)  
2. Cygwin with a full Python environment  
3. Any Linux or macOS system acting as the Ansible controller

The Windows host you want to configure must have WinRM enabled so Ansible can connect to it.

---

## Setup Using WSL (Recommended)

1. Install WSL:

```powershell
wsl --install```

## How to Modify the YAML File

Follow the steps below to customize `windows-setup.yml` according to your needs.

### 1. Open the YAML file
Use any text editor such as VS Code:

```bash
code windows-reset.yml```

### 2. Locate the section that installs applications

Find the Chocolatey package installation task:

- name: Install core apps
  win_chocolatey:
    name:
      - googlechrome
      - vscode
      - git
      - python
      - nodejs
      - docker-desktop
    state: present

### 3. Add a new application

Add the Chocolatey package name as a new entry under name:.
Example:

      - 7zip

### 4. Save the file

After editing, save your changes in the YAML file.

### 5. Run the playbook to apply changes

Execute:

ansible-playbook windows-reset.yml -i inventory
