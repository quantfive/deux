---
feature: token-auth-mfa
area: deux/authtoken/
created: 2026-06-15
last_updated: 2026-06-15
---

# Token Auth MFA

## Overview

Deux extends Django REST Framework's built-in token authentication to add an MFA gate. When a user with MFA enabled submits their username and password, the system triggers the appropriate challenge instead of immediately returning a token. The client must then re-submit with the MFA code (or a backup code) to receive the authentication token.

## Architecture

`ObtainMFAAuthToken` extends DRF's `ObtainAuthToken` view, swapping in `MFAAuthTokenSerializer` as its serializer. The serializer extends DRF's `AuthTokenSerializer` to accept two optional extra fields: `mfa_code` and `backup_code`.

The validation logic follows a clear priority:
1. If the user has no MFA or MFA is disabled — authenticate normally and return the token.
2. If MFA is enabled and neither code is supplied — trigger the challenge and return `{mfa_required: true, mfa_type: "<type>"}` with HTTP 200.
3. If `mfa_code` is supplied — verify it against the user's TOTP key; reject if invalid.
4. If `backup_code` is supplied — check and consume it, disabling MFA as a side effect; reject if invalid.
5. Supplying both codes simultaneously is rejected.

## Key Files

- `deux/authtoken/views.py` - `ObtainMFAAuthToken` view
- `deux/authtoken/serializers.py` - `MFAAuthTokenSerializer`
- `deux/authtoken/urls.py` - URL patterns for the token auth endpoint

## Keywords

token authentication, DRF token auth, ObtainAuthToken, MFA token, auth token, login, credential, mfa_code, backup_code, token endpoint
