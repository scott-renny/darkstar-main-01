# Automation and control node
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

Linux workstation provides interactive engineering and authorized administration. Git/GitHub CLI, Python environments, VS Code, SSH, AWS/Azure/GCP CLI and Docker Compose are recorded installed. Ansible and Terraform/OpenTofu are future tools when a concrete requirement warrants them; no deployment is claimed. No Kubernetes requirement.

Use reviewed configuration, scoped credentials, dry runs where supported, explicit approval for consequential changes and manual recovery paths. Keep private inventories and secrets outside public Git. The [Floci lab](../operations/floci.md) supports local experiments without real cloud charges. BISHOP integration is planned separately.
