# SysKick

**SysKick** is a bootstrap automation project to prepare fresh Linux servers for development or deployment.  
It combines **Ansible roles** and **Bash scripts** to enforce initial security and configure the environment.

## Features

- 🌐 Network bootstrap:
  - Configure **DNS** via `systemd-resolved`.
  - Or configure **APT proxy** if DNS is unavailable.
- 📦 Install essential packages and developer tools.
- 🐳 Install Docker using [geerlingguy.docker](https://galaxy.ansible.com/geerlingguy/docker).
  - Configure Docker proxy if required.
  - Add Docker user as sudoer.
- ⚡ Extensible design — add new roles and tasks as your needs grow.

## Structure

```bash
SysKick
├── ansible.cfg
├── inventory
│   ├── group_vars
│   │   └── all.yaml
│   └── hosts.yaml
├── playbook.yaml
├── README.md
└── roles
    ├── common
    │   └── tasks
    │       └── main.yaml
    ├── docker
    │   ├── handlers
    │   │   └── main.yml
    │   ├── tasks
    │   │   └── main.yml
    │   └── templates
    │       └── daemon.json.j2
    ├── network
    │   ├── handlers
    │   │   └── main.yml
    │   └── tasks
    │       └── main.yml
    └── zsh
        └── tasks
            ├── main.yaml
            ├── p10k.zsh
            └── zshrc
```

## Usage


Run the Ansible playbook:

```bash
ansible all -i inventory/hosts.yaml -m ping  # Check inventory access
ansible-inventory -i inventory/hosts.yaml --list # Check which commands are going to run
ansible-playbook -i inventory/hosts.yaml playbook.yaml # Run commands
```

## Configuration
Global vars are defined in `group_vars/all.yml`, e.g.:

```yaml
network_mode: "dns"     # options: dns, proxy, none
install_zsh: true       # install ZSH role or skip
apt_proxy_url: ""       # e.g. http://proxy.local:3142
```

## Roadmap

- Add hardenning scripts
- Add Git + global proxy config
- Add system monitoring agents
- Add CI/CD hooks for infrastructure bootstrap