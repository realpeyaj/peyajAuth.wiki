# Welcome to the peyajAuth Wiki!

peyajAuth is a high-performance, secure, and modern hybrid authentication solution for Spigot & Paper Minecraft servers (1.21+ & 26.2+). It bridges the gap between premium Java accounts, cracked clients, and Bedrock users while maintaining top-notch server security.

Use the navigation below or the sidebar to explore the documentation:

## Navigation

*   [Installation & Setup](Configuration.md): How to install the plugin and configure SQLite/MySQL databases and captchas.
*   [Commands & Permissions](Commands-&-Permissions.md): A comprehensive list of all plugin commands and permission nodes.
*   [Developer API](Developer-API.md): Guide on how to compile against and integrate with the peyajAuth API.

## Core Security Features

1.  **Zero-Trust Premium Auto-Login**: Automatically authenticates official Mojang accounts securely without requiring passwords.
2.  **Floodgate Compatibility**: Native Bedrock auto-bypass so console/mobile players don't have to enter login details.
3.  **Anti-Bot Captcha Gates**: Block entry from join-bots using Chat or Inventory captchas on connection.
4.  **Google Authenticator Two-Factor (2FA)**: Secure accounts with verification codes from Authy or Google Authenticator.
5.  **Recovery Emails**: Link and verify recovery emails asynchronously via SMTP verification codes.
6.  **Dynamic Timeouts & Inventory Hiding**: Configure separate timeouts for logins/registrations, and hide player inventories pre-login via PacketEvents.
