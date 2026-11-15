# Two-Factor Authentication

JustLogin supports **RFC 6238 TOTP** (Google Authenticator, Aegis, 2FAS, Bitwarden, Authy, ...). It is available to everyone with `justlogin.2fa` (default: everyone).

<img src="https://raw.githubusercontent.com/filasik/justLogin/main/docs/gallery/ingame-2fa-setup.png" alt="2FA setup" width="560">

## Enable

1. `/2fa setup` – you receive a clickable `otpauth://` link and the secret. Scan or add it in your authenticator app.
2. `/2fa confirm <6-digit code>` within 5 minutes.
3. **Eight single-use backup codes** are shown once. Store them safely.

## Log in

After the password, the dialog (or `/2fa verify <code>`) asks for a 6-digit code **or** a backup code.

<img src="https://raw.githubusercontent.com/filasik/justLogin/main/docs/gallery/ingame-2fa-verify.png" alt="2FA verification prompt" width="460">

## Disable

`/2fa disable <code>` – requires a valid current code or backup code so a hijacked session cannot simply remove 2FA.

## Server-side details

- Secrets are encrypted with **AES-256-GCM** using the key in `plugins/JustLogin/secrets.key`, which is kept **separate from the database**. Leaked SQL dumps alone do not reveal 2FA secrets.
- Each accepted TOTP time-step is remembered, so a code cannot be replayed.
- Backup codes are stored hashed and each works once.
- `totp.window-steps` allows ± 30 s clock drift per step; `totp.issuer` is the label in the app.

## Lost device or lost `secrets.key`

- Player lost the phone: `/jl reset2fa <player>`.
- `secrets.key` lost or replaced: existing 2FA secrets can no longer be decrypted (the player sees *"Could not verify 2FA secret due to a server key error"*). Reset them with `/jl reset2fa`. **Back up `secrets.key` together with your database.**

## Tips for server owners

- Set `totp.issuer` to your server name.
- Consider requiring staff accounts to use 2FA (enforce it through your own policy; JustLogin leaves it optional for players).
