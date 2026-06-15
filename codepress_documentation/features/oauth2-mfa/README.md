---
feature: oauth2-mfa
area: deux/oauth2/
created: 2026-06-15
last_updated: 2026-06-15
---

# OAuth2 MFA

## Overview

Deux integrates with `django-oauth-toolkit` to add an MFA gate to the OAuth2 password grant flow. When a user with MFA enabled requests a token using their username and password, the system triggers the appropriate challenge before issuing the token. The client must re-submit with the MFA code or backup code to complete the OAuth2 token exchange.

## Architecture

The integration is composed of two pieces that override the django-oauth-toolkit defaults:

`MFATokenView` extends `TokenView` and wires in the custom backend and validator via class attributes. `MFARequestBackend` extends `OAuthLibCore` to extract `mfa_code` and `backup_code` from the request body and pass them as extra credentials to the OAuthLib server. It also handles DRF request coercion so the body can be parsed correctly even when the request comes in through a DRF view.

`MFAOAuth2Validator` extends `OAuth2Validator` and overrides `validate_user` to implement the MFA check. The validation logic mirrors the token auth flow: trigger a challenge when credentials are correct but no code is provided, verify the TOTP code or consume the backup code when one is supplied, and reject the request on any mismatch.

URL-encoded request bodies are supported in addition to the standard OAuth2 form-encoded format, handled in `MFARequestBackend.extract_body`.

## Key Files

- `deux/oauth2/views.py` - `MFATokenView` — wires backend and validator
- `deux/oauth2/backends.py` - `MFARequestBackend` — extracts MFA credentials from request body
- `deux/oauth2/validators.py` - `MFAOAuth2Validator` — validates user with MFA gate
- `deux/oauth2/exceptions.py` - `ChallengeRequiredMessage` / `InvalidLoginError`
- `deux/oauth2/urls.py` - URL patterns for the OAuth2 token endpoint

## Keywords

OAuth2, django-oauth-toolkit, password grant, token endpoint, MFATokenView, MFARequestBackend, MFAOAuth2Validator, mfa_code, backup_code, OAuthLib, url-encoded, extra credentials
