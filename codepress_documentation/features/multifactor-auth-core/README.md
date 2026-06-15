---
feature: multifactor-auth-core
area: deux/
created: 2026-06-15
last_updated: 2026-06-15
---

# Multifactor Auth Core

## Overview

Deux is a Django REST Framework package that adds multifactor authentication (MFA) to existing Django applications. It provides an abstract model layer for storing per-user MFA state, a TOTP-based code generation and verification service, and a set of REST API endpoints for enabling, verifying, disabling, and recovering MFA.

## Architecture

The core is built around `AbstractMultiFactorAuth`, an abstract Django model that applications extend to attach MFA state to their user records. The library ships a concrete `MultiFactorAuth` subclass for projects that do not need customization. Application settings are read from a `DEUX` dict in Django's `settings.py` and exposed through a lazy `MFASettings` accessor that supports import-string resolution for pluggable components.

The REST API is exposed through Django Rest Framework generic views and serializers. Each challenge type follows a two-step flow: a request endpoint triggers the challenge delivery, and a verify endpoint confirms the code and enables MFA. A separate backup code endpoint allows authenticated users to retrieve a one-time recovery code that disables MFA when used.

## Key Files

- `deux/abstract_models.py` - Abstract `AbstractMultiFactorAuth` model with enable/disable/backup-code logic
- `deux/models.py` - Concrete `MultiFactorAuth` model (blank subclass of the abstract model)
- `deux/app_settings.py` - `MFASettings` class; reads from `settings.DEUX`, supports import-string resolution
- `deux/services.py` - TOTP code generation (`generate_mfa_code`), verification (`verify_mfa_code`), and `MultiFactorChallenge` dispatcher
- `deux/serializers.py` - DRF serializers for MFA detail, challenge request/verify, and backup codes
- `deux/views.py` - DRF generic views for MFA detail, SMS challenge request/verify, and backup codes
- `deux/urls.py` - URL patterns wired to the core views
- `deux/constants.py` - Challenge type constants (`SMS`, `DISABLED`)
- `deux/validators.py` - Phone number validator
- `deux/exceptions.py` - Custom exception types
- `deux/strings.py` - User-facing error and message strings

## Detailed Documentation

- [Settings Reference](./settings-reference.md) - All configurable `DEUX` settings and their defaults

## Keywords

MFA, multifactor authentication, two-factor authentication, 2FA, TOTP, OTP, Django, DRF, Django Rest Framework, backup code, challenge, SMS, abstract model, MultiFactorAuth, enable MFA, disable MFA, recovery code
