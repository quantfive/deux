# Settings Reference

> Part of [Multifactor Auth Core](./README.md)

All settings are placed under the `DEUX` key in Django's `settings.py`.

## Available Settings

| Setting | Default | Description |
|---|---|---|
| `BACKUP_CODE_DIGITS` | `12` | Number of characters in a backup code (taken from the start of the hex backup key, uppercased) |
| `MFA_CODE_NUM_DIGITS` | `6` | Number of digits in a TOTP code |
| `MFA_MODEL` | `"deux.models.MultiFactorAuth"` | Import path of the MFA model class; supports import-string notation |
| `SEND_MFA_TEXT_FUNC` | `"deux.notifications.send_mfa_code_text_message"` | Import path of the function used to send the MFA code via SMS |
| `STEP_SIZE` | `30` | TOTP time step in seconds |
| `TWILIO_ACCOUNT_SID` | `""` | Twilio account SID for SMS delivery |
| `TWILIO_AUTH_TOKEN` | `""` | Twilio auth token |
| `TWILIO_SMS_POOL_SID` | `""` | Twilio messaging service SID (from phone number) |

## Customization Points

- **Custom MFA model**: set `MFA_MODEL` to a subclass of `AbstractMultiFactorAuth` to add extra fields or behavior.
- **Custom SMS sender**: set `SEND_MFA_TEXT_FUNC` to any callable that accepts `(mfa_instance, mfa_code)` to replace the Twilio default with another SMS provider or a no-op for testing.
