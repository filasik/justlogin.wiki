# Migration (importing from other plugins)

`/jl import` scans `plugins/` for supported authentication plugins and imports their accounts into JustLogin.

## Supported sources

| Source | Command argument |
| :--- | :--- |
| AuthMe | `authme` |
| FastLogin | `fastlogin` |
| LibreLogin / LibrePremium | `librelogin` |
| LoginSecurity | `loginsecurity` |
| nLogin | `nlogin` |
| OpeNLogin | `openlogin` |
| LimboAuth | `limboauth` |
| Authy | `authy` |

Each importer reads the source plugin's SQLite file or MySQL / MariaDB settings (from its own config) so database passwords do not have to be typed in the console.

## Recommended procedure

1. **Back up** the old plugin's data and the server world data.
2. Install JustLogin and start the server once, then keep the old plugin's folder in `plugins/` (data only; the old jar can be removed).
3. Preview:

   ```
   /jl import auto --dry-run
   ```

4. If the preview looks right:

   ```
   /jl import auto
   ```

   Or one source at a time: `/jl import authme`.
5. Read `plugins/JustLogin/import-report-<timestamp>.txt` (written when rows were skipped).
6. Test with an existing account, then remove the old plugin completely.

`auto` runs the password importers first and **FastLogin last**, so Mojang UUIDs and online flags pair up with already imported accounts.

## What is imported

- Usernames and password hashes
- Permanent UUIDs where the source has them (the `game_uuid` is preserved across AuthMe + FastLogin imports)
- Email addresses and TOTP secrets where the source stores them
- Mojang / premium flags (FastLogin)

Legacy hashes (AuthMe `SHA-256` / `SHA-512`, `BCrypt`, `PBKDF2`, split `BCrypt-2A` / `Argon-2ID` formats) are normalised. They stay valid, and **every account is upgraded to Argon2id automatically on its next successful login** – players notice nothing.

Rows that cannot be imported are skipped and listed in the import report, so check it after every run.

## After migrating

- Run `/jl status <name>` on a few accounts to check hash algorithm and UUID.
- Tell players nothing changes except the login window; their passwords still work.
- Keep the old database backup for a while.

## Moving between JustLogin servers

Use `storage.type: mariadb` on all servers (see [Storage and Database](Storage-and-Database)) or copy the SQLite database plus `secrets.key` together.
