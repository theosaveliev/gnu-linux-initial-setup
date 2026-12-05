# gnu-linux-initial-setup

Baseline script for Ubuntu 24.04 LTS

## Requirements

```shell
% ansible-galaxy collection install -U -r requirements.yaml
% ansible-galaxy role install -f -r requirements.yaml
```

## Vault

```shell
% export ANSIBLE_VAULT_IDENTITY_LIST="test@~/.vault/ansible_test"
```

## System tasks

```shell
% ansible-playbook system.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519
% ansible-playbook system.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519 -e "target_hosts=node1" -t nft_apply
```

## Self-signed certs

```shell
% ansible-playbook ca_create.yaml -i inventory/hosts.yaml
% ansible-playbook ca_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519 -e "target_hosts=node1"
% ansible-playbook cert_create.yaml -i inventory/hosts.yaml
```

## SSH keys

```shell
% ansible-playbook ssh_key_create.yaml -i inventory/hosts.yaml
```

## SFTPGo setup

```shell
% ansible-playbook sftpgo_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519
```

## Transmission setup

```shell
% ansible-playbook transmission_install.yaml -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519
```

## Commands

```shell
% ansible all -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519 --forks 1 -b -a whoami
% ansible all -i inventory/hosts.yaml --private-key ~/.ssh/user1_ed25519 --forks 1 -b -m reboot
```

## Contributions

`ansible-lint` should run successfully.
