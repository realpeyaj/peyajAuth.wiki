# Commands & Permissions

Complete reference for player and administrative commands on Paper/Folia and Velocity.

---

## Player Commands

Available to all players by default.

| Command | Aliases | Description | Permission |
| :--- | :--- | :--- | :--- |
| `/register <password> <confirm>` | `/reg` | Registers a new offline account password. | `peyajauth.register` |
| `/login <password>` | `/l` | Logs into an existing account. | `peyajauth.login` |
| `/logout` | — | Ends your active session and returns you to pre-login restrictions. | `peyajauth.logout` |
| `/setpassword <password> <confirm>` | `/setpass` | Sets an initial password on an authenticated account without one (allows Premium/Bedrock players to store a password for external web dashboards without losing auto-login). | `peyajauth.setpassword` |
| `/changepassword <old> <new>` | `/cp`, `/passwd` | Changes your current account password. | `peyajauth.changepassword` |
| `/unregister [confirm <password\|2fa-code>\|cancel]` | — | Two-step account deletion. Run `/unregister` to start a 60-second pending request, then `/unregister confirm <password\|2fa-code>` to delete or `/unregister cancel` to abort. | `peyajauth.register` |
| `/disconnect` | — | Disconnects cleanly from the server or auth limbo. | `peyajauth.login` |
| `/captcha <code>` | — | Solves an active chat captcha challenge. | *(None)* |
| `/email <show\|add\|change\|remove\|confirm>` | — | Links and verifies a recovery email address. | `peyajauth.login` |
| `/2fa <setup\|confirm\|verify\|disable>` | — | Configures Google Authenticator / Authy TOTP two-factor authentication. | `peyajauth.login` |

---

## Admin Commands

Restricted to Server Operators (OPs) or staff with the required permission nodes. Under `peyajauth.admin`, all child permissions below are granted automatically.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/auth status` | Shows version, mode, database health, Mojang API endpoint status, and active hooks. | `peyajauth.info` / `peyajauth.admin` |
| `/auth info <player>` | Displays account details (auth mode, IP, first join, last login). | `peyajauth.info` |
| `/auth alts <player\|ip>` | Lists all accounts associated with a player's IP or a specific IP address. | `peyajauth.info` / `peyajauth.admin` |
| `/auth history <player> [limit]` | Shows recent authentication events for a player (1–50 entries, default 10). | `peyajauth.info` / `peyajauth.admin` |
| `/auth force <player>` | Force-authenticates an online player without a password. | `peyajauth.force` |
| `/auth logout <player>` | Terminates a player's active session and forces re-login (aliases: `forcelogout`, `abortsession`). | `peyajauth.force` / `peyajauth.admin` |
| `/auth unregister <player>` | Deletes a player's account record from the database. | `peyajauth.unregister` |
| `/auth changepassword <player> <newPassword>` | Directly resets/sets a player's password (alias: `setpassword`). | `peyajauth.changepassword.admin` / `peyajauth.admin` |
| `/auth premium <player>` | Switches a player's account mode to premium auto-login. | `peyajauth.force` |
| `/auth cracked <player>` | Switches a player's account mode to password-based cracked login. | `peyajauth.force` |
| `/auth 2fa disable <player>` | Disables TOTP 2FA on a player's account (e.g., lost device recovery). | `peyajauth.admin` |
| `/auth gui` | Opens the in-game Admin GUI *(Paper only)*. | `peyajauth.admin` |
| `/auth setspawn` | Sets the auth lobby spawn to your current location *(Paper only)*. | `peyajauth.admin` |
| `/auth spawn` | Teleports you to the configured auth spawn *(Paper only)*. | `peyajauth.admin` |
| `/auth backup` | Triggers an immediate GZIP backup of the SQLite database. | `peyajauth.admin` |
| `/auth import <file.db>` | Imports accounts and password hashes from an AuthMe SQLite database (alias: `migrate`). | `peyajauth.migrate` |
| `/auth clearcache [player]` | Clears cached Mojang lookups and resets endpoint cooldowns. | `peyajauth.reload` / `peyajauth.admin` |
| `/auth reload` | Reloads all configuration and message files without restarting. | `peyajauth.reload` |
| `/auth help` | Displays the admin command list in-game. | `peyajauth.admin` |

*(On Velocity, `/peyajauth` is also supported alongside `/auth`.)*
