# peyajAuth Wiki

**peyajAuth** is a lightweight, secure hybrid authentication plugin for Minecraft `1.21–26.4` servers (**Paper**, **Folia**, **Canvas**) and **Velocity** proxy networks (Java 21+). Official Mojang and Floodgate Bedrock accounts authenticate automatically with zero passwords, while offline/cracked accounts are protected behind password hashing and pre-login restrictions.

---

## Pages

- [Setup & Configuration](Configuration) — Installation for Paper/Folia and Velocity, database setup, security options, Discord webhooks, and PlaceholderAPI tags.
- [Commands & Permissions](Commands-&-Permissions) — Complete list of player and admin commands, aliases, and permission nodes.
- [Developer API](Developer-API) — Hooking into peyajAuth on Paper or Velocity via Gradle/Maven, API methods, and custom events.

---

## How Connections Work

| Account Type | Verification | Flow |
| :--- | :--- | :--- |
| **Premium Java** | Mojang Netty handshake (`1.21–26.4`, X25519 + RSA) | Auto-logged in immediately, no password or limbo |
| **Bedrock (Floodgate)** | Floodgate / Geyser UUID detection | Auto-login bypass when enabled, no limbo |
| **Cracked / Offline** | Password hashing (`SHA-256`, `Argon2`, `BCrypt`) + optional 2FA & captcha | Restricted at spawn (or isolated in Velocity's embedded NanoLimbo) until verified |

---

## Key Capabilities

- **Hybrid Auto-Login** — Native Mojang encryption verification and Floodgate Bedrock auto-bypass with zero external auth servers.
- **Embedded Velocity Limbo** — Built-in NanoLimbo virtual void world isolates unauthenticated cracked logins on Velocity with zero extra servers to host.
- **Account Security** — Configurable SHA-256, Argon2id, or BCrypt hashing, TOTP 2FA (Google Authenticator / Authy with QR maps), SMTP email recovery, `/setpassword` for web portals, and two-step `/unregister` confirmation.
- **Native Dialog UI** — Minecraft `1.21.6+` native modal login and registration screens with automatic chat fallback on older clients.
- **Anti-Bot & Session Control** — Chat/GUI captchas, brute-force IP lockouts, duplicate-login protection, IP account limits, and session resumption.
- **Flexible Storage & Migration** — Zero-setup SQLite (with automated GZIP backups) or HikariCP-pooled MySQL/MariaDB, one-command AuthMe import (`/auth import`), and automatic offline/online playerdata, EssentialsX, and LuckPerms migration.
- **Folia & Ecosystem Ready** — Region-safe Folia/Canvas scheduling, ViaVersion support, in-game Admin GUI, Discord webhooks, PlaceholderAPI expansion, and Java Developer API.
