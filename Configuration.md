# Setup & Configuration Guide

Setup instructions and key configuration options for Paper/Folia (`1.21–26.4`) and Velocity networks.

---

## Installation

### Paper / Folia / Canvas
1. Download `peyajAuth-Paper-1.9.2-hotfix.jar` from [Modrinth](https://modrinth.com/plugin/peyajauth).
2. Place it in your server's `plugins/` folder.
3. Set `online-mode=false` in `server.properties` (peyajAuth handles Mojang verification for premium players natively).
4. Restart your server and run `/auth status` to confirm startup.

### Velocity Proxy
1. Download `peyajAuth-Velocity-1.9.2-hotfix.jar` from [Modrinth](https://modrinth.com/plugin/peyajauth).
2. Place it in your Velocity proxy's `plugins/` folder.
3. Set `online-mode = false` in `velocity.toml`.
4. Restart Velocity. Verified Premium Java and Floodgate Bedrock players route straight to your lobby, while cracked players authenticate inside the built-in NanoLimbo void automatically.
5. *(Optional)* To share accounts across multiple proxies or backend servers, switch `database.yml` to `mysql` or `mariadb` and configure a shared `bridge.secret` in `config.yml`.

---

## Database (`database.yml`)

SQLite works out of the box with zero configuration. Switch to `mysql` or `mariadb` for multi-server networks.

```yaml
# Available storage types: 'sqlite', 'mysql', 'mariadb'
type: sqlite

pool:
  max-size: 10
  min-idle: 2
  idle-timeout-ms: 600000
  max-lifetime-ms: 1800000
  connection-timeout-ms: 30000

mysql:
  host: localhost
  port: 3306
  database: peyajauth
  username: root
  password: ""
  use-ssl: false

sqlite:
  file: "auth.db"
```

---

## Premium, Bedrock & Migration (`premium.yml`)

```yaml
# 'auto' detects proxy forwarding; falls back to standalone Netty handshake
mode: auto

cache:
  expiration: 24h

mojang-outage:
  # 'kick' (default) or 'crack' (allow password fallback during Mojang outages)
  fallback: kick
  kick-message: "<red>Mojang authentication servers are currently down. Please try again later."

# Automatically bypass passwords/limbo for Floodgate Bedrock players
floodgate-auto-bypass: true

cracked-players:
  # Allow offline clients using a Mojang-taken username to register/login with a password
  allow-premium-usernames: true
  # Disabled by default for performance; use SkinsRestorer if you want cracked skins
  fetch-premium-skins: false

# Automatically syncs offline <-> online playerdata, advancements, stats, EssentialsX & LuckPerms
data-migration:
  enabled: true
  essentials: true
  luckperms: true
  force-offline-uuid: false
```

---

## Key Settings (`config.yml`)

### Hashing, Passwords & Security
```yaml
password:
  minimum-length: 8
  maximum-length: 64
  require-number: true
  require-uppercase: true
  require-lowercase: true
  require-symbol: false
  disallow-username: true

brute-force:
  enabled: true
  max-attempts: 5
  cooldown-minutes: 10
  ip-lock-enabled: true
  admin-notifications: true

security:
  # Options: 'sha256', 'argon2', 'bcrypt'
  algorithm: sha256
  max-accounts-per-ip: 2
  prevent-duplicate-login: true
  allow-same-ip-reconnect: true
  combat-logout-cooldown: 10
```

### Login Timers, Captcha & 2FA
```yaml
login-timeout: 60
register-timeout: 120

countdown:
  enabled: true
  mode: "bossbar" # 'bossbar' or 'actionbar'
  color: "YELLOW"

captcha:
  enabled: false
  mode: chat # 'chat' or 'gui'

two-factor:
  # Global toggle for Google Authenticator / TOTP 2FA
  enabled: true
```

### Native Dialog UI (`1.21.6+`)
```yaml
dialog:
  enabled: false
  can-close-with-escape: false
  show-cancel-button: false
  show-disconnect-button: true
  suppress-chat-reminders: true
  input-width: 200
```

### Email Recovery & Discord Webhooks
```yaml
email:
  enabled: false
  host: "smtp.gmail.com"
  port: 587
  username: "your-email@gmail.com"
  password: "your-app-password"
  ssl: false
  from-name: "peyajAuth Verification"

webhook:
  enabled: false
  url: ""
  bot-name: "peyajAuth"
  mask-ips: false
  events:
    register: true
    login-success: false
    login-failed: true
    lockout: true
    password-change: true
    two-factor: true
    admin-actions: true
```

---

## PlaceholderAPI (Paper)

When PlaceholderAPI is installed, peyajAuth registers the following placeholders automatically:

| Placeholder | Output |
| :--- | :--- |
| `%peyajauth_authenticated%` | `yes` or `no` |
| `%peyajauth_registered%` | `yes` or `no` |
| `%peyajauth_premium%` | `yes` or `no` |
| `%peyajauth_lastlogin%` | Formatted timestamp (`yyyy-MM-dd HH:mm:ss`) or `Never` |
| `%peyajauth_firstjoin%` | Formatted timestamp (`yyyy-MM-dd HH:mm:ss`) or `Never` |
| `%peyajauth_loginattempts%` | Current failed login attempt count |
