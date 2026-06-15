---
feature: sms-challenge
area: deux/
created: 2026-06-15
last_updated: 2026-06-15
---

# SMS Challenge

## Overview

The SMS challenge is the primary MFA delivery mechanism in Deux. When a user initiates MFA enrollment, the system generates a TOTP code and sends it to the user's phone via Twilio. The user then submits the code back to verify ownership of the phone number, which activates MFA on their account.

## Architecture

The two-step SMS enrollment flow is handled by a pair of DRF endpoints. The request step accepts a phone number, triggers code generation via the `MultiFactorChallenge` service, and sends the code through the configured SMS function. The verify step checks the submitted code using TOTP verification with a ±1 time-step drift window to account for clock skew, then enables MFA on success.

The default SMS delivery function uses the Twilio REST API. It can be swapped out entirely via the `SEND_MFA_TEXT_FUNC` setting, making it straightforward to use other SMS providers or a stub during testing.

Codes are generated using the `django-otp` TOTP implementation with the per-user `sms_secret_key` stored on the MFA model. Verification checks the current time step plus one step before and after to handle slight time differences.

## Key Files

- `deux/services.py` - `generate_mfa_code` / `verify_mfa_code` — TOTP generation and verification; `MultiFactorChallenge` — dispatches to the SMS challenge method
- `deux/notifications.py` - `send_mfa_code_text_message` — default Twilio SMS delivery function
- `deux/serializers.py` - `SMSChallengeRequestSerializer` / `SMSChallengeVerifySerializer`
- `deux/views.py` - `SMSChallengeRequestDetail` / `SMSChallengeVerifyDetail`
- `deux/urls.py` - `/sms/request/` and `/sms/verify/` URL patterns
- `deux/exceptions.py` - `InvalidPhoneNumberError` / `TwilioMessageError` / `FailedChallengeError`

## Keywords

SMS, Twilio, TOTP, OTP, one-time password, phone number, MFA enrollment, challenge request, challenge verify, time-based, drift, text message, two-factor
