# Maurice Tambay

Infrastructure automation: idempotent Ansible that reconciles firewalls, identity, storage and CI tooling through their REST APIs, with check mode, dual-stack networking and a secrets scan on every change.

## Public work

- [**ansible-roles**](https://github.com/Doctor-Moe/ansible-roles): self-contained roles, each with its own README, linted on every push.
  - `opnsense_*`: declarative management of an OPNsense firewall pair through its REST API.
  - `keycloak_config`, `freeipa_config`, `warpgate_config`, `portainer_config`, `ascender_config`, `semaphore_config`: bring a running product in line with a declared configuration.
  - `truenas_storage`, `truenas_ipa`, `truenas_certificate`: storage, directory service and certificates on TrueNAS.

## Working principles

- Everything is declared first and applied by a role; scripts only read, move data or back up.
- Every change is checked before it is applied (`--check --diff`) and read back afterwards.
- No secret in a repository: encrypted at rest, scanned on every commit.
