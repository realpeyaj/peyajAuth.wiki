# Commands & Permissions

A complete list of all player and admin commands in peyajAuth.

---

## Player Commands

These commands are available to **all players by default** so they can join and protect their accounts.

### `/register <password> <confirm>`
*   **Shortcut**: `/reg`
*   **What it does**: Creates a new password for your account.
*   **Permission**: `peyajauth.register` (Default: Everyone)

### `/login <password>`
*   **Shortcut**: `/l`
*   **What it does**: Logs into your existing account.
*   **Permission**: `peyajauth.login` (Default: Everyone)

### `/logout`
*   **What it does**: Logs you out so someone else cannot use your account.
*   **Permission**: `peyajauth.logout` (Default: Everyone)

### `/changepassword <oldPassword> <newPassword>`
*   **Shortcut**: `/cp`, `/passwd`
*   **What it does**: Updates your account with a new password.
*   **Permission**: `peyajauth.changepassword` (Default: Everyone)

### `/unregister <password>`
*   **What it does**: Deletes your own account password if you want to reset your account.
*   **Permission**: `peyajauth.register` (Default: Everyone)

### `/disconnect`
*   **What it does**: Disconnects you cleanly from the waiting room or server.
*   **Permission**: `peyajauth.login` (Default: Everyone)

### `/captcha <code>`
*   **What it does**: Solves the anti-bot test if chat mode is enabled.
*   **Permission**: None (Default: Everyone)

### `/email <show|add|change|remove|confirm>`
*   **What it does**: Link a recovery email to your account so you can reset your password if you forget it.
*   **Permission**: `peyajauth.login` (Default: Everyone)

### `/2fa <setup|confirm|verify|disable>`
*   **What it does**: Set up Google Authenticator (two-factor authentication) for extra security on your account.
*   **Permission**: `peyajauth.login` (Default: Everyone)

---

## Admin Commands

These commands are restricted to **Server Operators (OPs)** or staff with the required permissions.

### `/auth reload`
*   **What it does**: Reloads the configuration files and message texts without restarting the server.
*   **Permission**: `peyajauth.reload` (Default: OP)

### `/auth force <player>`
*   **What it does**: Manually logs a player in or out.
*   **Permission**: `peyajauth.force` (Default: OP)

### `/auth unregister <player>`
*   **What it does**: Deletes a player's password and registration so they can re-register.
*   **Permission**: `peyajauth.unregister` (Default: OP)

### `/auth premium <player>`
*   **What it does**: Sets a player to automatic paid login (they will not need passwords).
*   **Permission**: `peyajauth.force` (Default: OP)

### `/auth cracked <player>`
*   **What it does**: Sets a player to password login.
*   **Permission**: `peyajauth.force` (Default: OP)

### `/auth info <player>`
*   **What it does**: Shows helpful details about an account (registration date, IP address, paid status).
*   **Permission**: `peyajauth.info` (Default: OP)

### `/auth gui`
*   **What it does**: Opens an easy-to-use in-game menu to manage player accounts.
*   **Permission**: `peyajauth.admin` (Default: OP)

### `/auth setspawn`
*   **What it does**: Sets the login waiting point to where you are standing (Paper servers).
*   **Permission**: `peyajauth.admin` (Default: OP)

### `/auth spawn`
*   **What it does**: Teleports you directly to the login waiting point (Paper servers).
*   **Permission**: `peyajauth.admin` (Default: OP)

### `/auth import <file.db>`
*   **What it does**: Imports player accounts from an existing AuthMe database file.
*   **Permission**: `peyajauth.migrate` (Default: OP)

### `/auth 2fa disable <player>`
*   **What it does**: Turns off Google Authenticator for a player if they lost their phone or 2FA app.
*   **Permission**: `peyajauth.admin` (Default: OP)

### `/auth help`
*   **What it does**: Displays the full list of admin commands in-game.
*   **Permission**: `peyajauth.admin` (Default: OP)
