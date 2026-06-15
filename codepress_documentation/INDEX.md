# Codepress Documentation Index

| Feature | Slug | Area | Last Updated | Summary |
|---|---|---|---|---|
| Multifactor Auth Core | `multifactor-auth-core` | `deux/` | 2026-06-15 | Core MFA model, settings, TOTP service, and REST API for enabling/disabling/verifying MFA and managing backup codes. |
| SMS Challenge | `sms-challenge` | `deux/` | 2026-06-15 | Two-step SMS enrollment flow using Twilio and TOTP; the primary MFA delivery mechanism in Deux. |
| Token Auth MFA | `token-auth-mfa` | `deux/authtoken/` | 2026-06-15 | DRF token authentication extended with an MFA gate; supports mfa_code and backup_code on the token endpoint. |
| OAuth2 MFA | `oauth2-mfa` | `deux/oauth2/` | 2026-06-15 | django-oauth-toolkit integration that adds MFA verification to the OAuth2 password grant token endpoint. |
