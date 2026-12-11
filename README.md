# gnu-linux-initial-setup

Baseline script for Internet-facing hosts.

Tested OS: 24.04 LTS

## Requirements

```shell
% ansible-galaxy collection install -r requirements.yaml
% ansible-galaxy role install -r requirements.yaml
```

## System tasks

```shell
% ansible-playbook system.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519
% ansible-playbook system.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 -e "target_hosts=hostname" -t nft_apply
```

## Self-signed certs

```shell
% ansible-playbook ca_create.yaml -i inventory/hosts.yaml
% ansible-playbook ca_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 -e "target_hosts=hostname"
% ansible-playbook cert_create.yaml -i inventory/hosts.yaml
```

## SSH keys

```shell
% ansible-playbook ssh_key_create.yaml -i inventory/hosts.yaml
```

## SFTPGo setup

```shell
% ansible-playbook sftpgo_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 -e "target_hosts=hostname"
```

## Transmission setup

```shell
% ansible-playbook transmission_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 -e "target_hosts=hostname"
```

## Commands

```shell
% ansible all -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 --forks 1 -b -a whoami
% ansible all -i inventory/hosts.yaml --private-key ~/.ssh/user_ed25519 --forks 1 -b -m reboot
```

## Contributions

`ansible-lint` should run successfully.
