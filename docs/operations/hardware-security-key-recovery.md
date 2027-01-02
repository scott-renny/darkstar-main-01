# Hardware Security-Key Recovery
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Status:** Enrollment partially verified; recovery drill planned  
**Owner:** Linux workstation Identity Owner  
**Version:** 0.2  
**Last reviewed:** 2026-12-20

## Purpose

Enroll and recover phishing-resistant authentication on Linux workstation without creating a single-key lockout or publishing account-registration details.

## Enrollment baseline

1. Confirm the service supports FIDO2/WebAuthn and review its recovery model.
2. Enroll the assigned primary workstation key.
3. Enroll an approved backup key or independent recovery factor.
4. Name registrations using a private inventory convention.
5. Test sign-in with each factor in a separate browser session.
6. Confirm recovery codes or administrative recovery are stored securely offline.
7. Record only sanitized completion evidence publicly.

## Recovery

1. Verify the requester and affected account through an independent factor.
2. Use the tested backup key or approved service recovery path.
3. Revoke the missing, stolen, or failed key registration.
4. Review recent authentication activity.
5. Enroll and test a replacement key.
6. Rotate related credentials when compromise cannot be excluded.
7. Update the private registration inventory and incident/change record.

## Guardrails

- Never expose PINs, recovery codes, credential IDs, attestation details, account lists, or serial numbers.
- Do not remove the last working factor before its replacement is tested.
- Do not make one portable key the only recovery path for multiple critical accounts.
- Keep workstation, mobile, and administrative-key roles separated where practical.
- Treat a lost key as a security event until account activity and possession risk are assessed.

## Validation gate

Recovery acceptance remains Planned until loss of the primary key is simulated and the backup-factor, revocation, replacement, and audit steps succeed.

## December 20 scoped validation

Native FIDO2 tooling was installed from the configured distribution repositories; package integrity passed. Three physical authenticators were discovered and PIN-protected credential metadata verified without resets. Phishing-resistant two-step login was enrolled and independently validated with all three devices for a supported service, including safe migration of a legacy registration. A separate resident-passkey enrollment failed on Linux with two authenticators; cross-platform validation is deferred. Existing access was preserved. Local OS login, SSH integration, mobile use, and simulated loss/revocation/replacement are not yet verified. Private account and inventory details are retained in the GRC source of record.
