# Setup & Configuration Guide

This guide walks you through setting up peyajAuth on your server or network and customizing its settings.

---

## Installation

### For a Single Server (Paper / Spigot)
1. Download `peyajAuth-Paper-1.7.1.jar`.
2. Place the file inside your server's `plugins/` folder.
3. Make sure `online-mode` is set to `false` in your `server.properties` (the plugin will safely handle checking paid accounts).
4. Restart your server to generate the configuration files inside `plugins/peyajAuth/`.

### For a Proxy Network (Velocity)
1. Download `peyajAuth-Velocity-1.7.1.jar`.
2. Place the file inside your Velocity proxy `plugins/` folder.
3. Make sure `online-mode = false` is set in your `velocity.toml`.
4. Restart your Velocity proxy.
5. That's it! Velocity will handle player logins and provide the built-in waiting room automatically.
6. *(Optional)* If you want to connect multiple backend servers to a single shared database (like MySQL or MariaDB), configure `database.yml` on Velocity and on any backend Paper servers where you want stats synced.

---

## Database Settings (`database.yml`)

peyajAuth works out of the box with **SQLite** (a local file that requires zero setup). If you want to connect multiple servers together, you can switch to **MySQL** or **MariaDB**.

```yaml
# Options: SQLITE, MYSQL, MARIADB
type: SQLITE

sqlite:
  file-name: auth.db

mysql:
  host: localhost
  port: 3306
  database: minecraft
  username: root
  password: ""
```

---

## Anti-Bot Captcha (`config.yml`)

To stop automated bots from spamming your server with registrations, you can turn on the anti-bot test:

```yaml
captcha:
  # Turn the anti-bot test on or off
  enabled: true
  # Verification style: 'gui' (click an item in a chest) or 'chat' (type a code in chat)
  mode: gui
```

---

## Account Limits & Lockouts (`config.yml`)

Prevent players from creating too many accounts or trying to guess passwords:

```yaml
security:
  # Maximum number of accounts that can register from the same internet connection
  max-accounts-per-ip: 2
  
  # Protect against password guessing
  brute-force:
    # How many wrong password tries before an account is locked
    max-attempts: 5
    # How many minutes the account stays locked
    lockout-duration-minutes: 15
```

---

## Login & Register Timers (`config.yml`)

Give players enough time to type their password before they are disconnected:

```yaml
restrictions:
  # Seconds a registered player has to log in
  login-timeout: 30
  
  # Seconds a new player has to create their password
  register-timeout: 60
  
  # Keep player inventories hidden until they log in
  hide-inventory: true
```

---

## Email Password Recovery (`config.yml`)

Allow players to link their email address so they can reset their password if they ever forget it:

```yaml
email:
  # Turn email recovery on or off
  enabled: false
  
  # Email sending settings (SMTP)
  host: smtp.gmail.com
  port: 587
  username: your-email@gmail.com
  password: your-app-password
  from-address: no-reply@yourserver.com
  ssl-enabled: false
  starttls-enabled: true
```
