# Commands & Permissions

This page lists all commands and permission nodes available in peyajAuth.

## Player Commands

These permissions are assigned to **all players by default** so they can register and authenticate on join.

### `/register <password> <confirm>`
*   **Alias**: `/reg`
*   **Description**: Creates a new user profile using a password.
*   **Permission**: `peyajauth.register` (Default: `true`)

### `/login <password>`
*   **Alias**: `/l`
*   **Description**: Logs a player into their account.
*   **Permission**: `peyajauth.login` (Default: `true`)

### `/logout`
*   **Description**: Logs a player out, locking their active session.
*   **Permission**: `peyajauth.logout` (Default: `true`)

### `/changepassword <old> <new>`
*   **Description**: Modifies a player's credentials.
*   **Permission**: `peyajauth.changepassword` (Default: `true`)

### `/email <show|add|change|remove|confirm>`
*   **Description**: Manage recovery email links. Dispatches confirmation codes for validation.
*   **Permission**: `peyajauth.login` (Default: `true`)

### `/2fa <setup|confirm|verify|disable>`
*   **Description**: Google Authenticator (TOTP) two-factor authentication setup and verification.
*   **Permission**: `peyajauth.login` (Default: `true`)

---

## Administrative Commands

These permissions are restricted to **Server Operators (OPs) by default**.

### `/auth reload`
*   **Description**: Reloads configuration files and localization values.
*   **Permission**: `peyajauth.reload` (Default: `op`)

### `/auth force <player>`
*   **Description**: Forced administrative session overrides.
*   **Permission**: `peyajauth.force` (Default: `op`)

### `/auth unregister <player>`
*   **Description**: Deletes a player profile from the database.
*   **Permission**: `peyajauth.unregister` (Default: `op`)

### `/auth premium <player>`
*   **Description**: Changes a player's registration authentication mode to premium (online-mode UUID bypass).
*   **Permission**: `peyajauth.force` (Default: `op`)

### `/auth cracked <player>`
*   **Description**: Changes a player's registration authentication mode to cracked (offline-mode password entry).
*   **Permission**: `peyajauth.force` (Default: `op`)

### `/auth info <player>`
*   **Description**: Displays metadata (UUID, registration date, IP address, and Premium mode status) for a player account.
*   **Permission**: `peyajauth.info` (Default: `op`)

### `/auth gui`
*   **Description**: Opens the interactive, multi-page chest GUI for administrative management of all registered server accounts.
*   **Permission**: `peyajauth.admin` (Default: `op`)

### `/auth setspawn`
*   **Description**: Set the lobby spawn location to your current position.
*   **Permission**: `peyajauth.admin` (Default: `op`)

### `/auth spawn`
*   **Description**: Teleport directly to the authentication lobby spawn.
*   **Permission**: `peyajauth.admin` (Default: `op`)

### `/auth help`
*   **Description**: Displays the administrative commands help menu.
*   **Permission**: `peyajauth.admin` (Default: `op`)

### `/auth migrate`
*   **Description**: Verify and apply future database schema migrations/upgrades.
*   **Permission**: `peyajauth.migrate` (Default: `op`)

### `/auth import`
*   **Description**: Import database records from legacy auth plugins (coming soon).
*   **Permission**: `peyajauth.migrate` (Default: `op`)

### `/auth 2fa disable <player>`
*   **Description**: Force disable 2FA security for a target player.
*   **Permission**: `peyajauth.admin` (Default: `op`)

