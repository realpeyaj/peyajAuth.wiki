# Developer API Guide

Welcome to the **peyajAuth Developer API** documentation. 

peyajAuth provides a clean, decoupled public API for both **Spigot/Paper** backend servers and **Velocity** proxy networks. It allows external plugins (such as Discord bridges, spawn managers, minigame lobbies, web portals, and custom authentication companions) to query player authentication status, hook into login/register events, and trigger programmatic logins.

---

## 1. Adding peyajAuth API to Your Project

The peyajAuth API contains strictly public interfaces and event classes. It contains no internal server logic or dependencies.

### Option A: Via JitPack (Recommended)

#### Gradle Kotlin DSL (`build.gradle.kts`):
```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.realpeyaj:peyajauth-api:1.6.9")
}
```

#### Gradle Groovy DSL (`build.gradle`):
```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.realpeyaj:peyajauth-api:1.6.9'
}
```

#### Maven (`pom.xml`):
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.realpeyaj</groupId>
        <artifactId>peyajauth-api</artifactId>
        <version>1.6.9</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Option B: Via Local JAR

Download `peyajAuth-API-1.6.9.jar` and place it into your project's `libs/` folder:

```kotlin
dependencies {
    compileOnly(files("libs/peyajAuth-API-1.6.9.jar"))
}
```

---

## 2. Declaring Plugin Dependencies

### For Paper/Spigot (`plugin.yml`):
Ensure your plugin loads after peyajAuth:
```yaml
depend: [peyajAuth]
# Or use 'softdepend' if peyajAuth is optional:
# softdepend: [peyajAuth]
```

### For Velocity (`velocity-plugin.json` or `@Plugin` annotation):
```java
@Plugin(
    id = "myplugin",
    name = "MyPlugin",
    version = "1.0.0",
    dependencies = {
        @Dependency(id = "peyajauth", optional = true)
    }
)
```

---

## 3. Paper API Guide

### Obtaining the API Instance
You can retrieve the `PeyajAuthAPI` singleton through any of the following methods:

```java
import me.peyaj.peyajauth.api.PeyajAuthAPI;
import me.peyaj.peyajauth.api.PeyajAuthProvider;
import org.bukkit.Bukkit;

// Method 1: Direct Singleton (Recommended)
PeyajAuthAPI api = PeyajAuthAPI.getInstance();

// Method 2: Static Provider
PeyajAuthAPI api = PeyajAuthProvider.get();

// Method 3: Bukkit ServicesManager
PeyajAuthAPI api = Bukkit.getServicesManager().load(PeyajAuthAPI.class);
```

### API Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isAuthenticated(Player player)` | `boolean` | Returns `true` if the player has entered their password or auto-logged in. |
| `isPremium(Player player)` | `boolean` | Returns `true` if the player was verified via official Mojang online-mode. |
| `isBedrockPlayer(Player player)` | `boolean` | Returns `true` if the player joined via Floodgate or Geyser Bedrock. |
| `login(Player player)` | `void` | Marks the player as authenticated and removes all lobby restrictions. |
| `forceLogin(Player player)` | `void` | Alias for `login(player)` (auto-login bypass). |
| `logout(Player player)` | `void` | De-authenticates an active session and applies lobby freeze/restrictions. |
| `register(Player player, String password)` | `void` | Registers an account with the given password and logs them in. |
| `unregister(Player player)` | `void` | Deletes the player's account from the database and logs them out. |

### Paper Usage Example:
```java
import me.peyaj.peyajauth.api.PeyajAuthAPI;
import org.bukkit.entity.Player;

public class AuthHook {
    private final PeyajAuthAPI api = PeyajAuthAPI.getInstance();

    public void checkPlayer(Player player) {
        if (!api.isAuthenticated(player)) {
            player.sendMessage("You must log in first!");
            return;
        }

        if (api.isPremium(player)) {
            player.sendMessage("Welcome verified Java Premium player!");
        } else if (api.isBedrockPlayer(player)) {
            player.sendMessage("Welcome Bedrock Edition player!");
        }
    }
}
```

---

## 4. Paper Custom Events

peyajAuth fires standard Bukkit events when players authenticate, register, or change credentials. All events inherit from `org.bukkit.event.player.PlayerEvent`.

### Available Events

| Event Class | When It Fires |
| :--- | :--- |
| `PlayerAuthenticateEvent` | Fired when a player completes login or bypasses via session/premium. |
| `PlayerRegisterEvent` | Fired when a new player successfully creates an account password. |
| `PlayerLogoutEvent` | Fired when a player executes `/logout` or is de-authenticated. |
| `PlayerFailedLoginEvent` | Fired when a player inputs an incorrect password or fails captcha. |
| `PlayerPasswordChangeEvent` | Fired when a player successfully changes their account password. |
| `PlayerPremiumLoginEvent` | Fired when an official Mojang paid account auto-authenticates. |

### Event Listener Example:
```java
import me.peyaj.peyajauth.event.PlayerAuthenticateEvent;
import me.peyaj.peyajauth.event.PlayerRegisterEvent;
import me.peyaj.peyajauth.event.PlayerFailedLoginEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyAuthListener implements Listener {

    @EventHandler
    public void onLogin(PlayerAuthenticateEvent event) {
        event.getPlayer().sendMessage("§aWelcome back! Enjoy your stay.");
    }

    @EventHandler
    public void onRegister(PlayerRegisterEvent event) {
        event.getPlayer().sendMessage("§eThank you for registering on our server!");
    }

    @EventHandler
    public void onFailedLogin(PlayerFailedLoginEvent event) {
        // Can be used for custom alerts, Discord webhooks, or analytics
    }
}
```

---

## 5. Velocity Proxy API Guide

When running on a Velocity proxy network, authentication happens at the proxy level. Other Velocity plugins can query `PeyajAuthVelocityAPI` from Velocity's `ServicesManager`.

### Obtaining the Velocity API Instance

```java
import com.velocitypowered.api.proxy.ProxyServer;
import me.peyaj.peyajauth.api.PeyajAuthVelocityAPI;
import com.google.inject.Inject;

public class VelocityHook {
    private final PeyajAuthVelocityAPI api;

    @Inject
    public VelocityHook(ProxyServer server) {
        this.api = server.getServicesManager()
            .query(PeyajAuthVelocityAPI.class)
            .orElseThrow(() -> new IllegalStateException("peyajAuth is not installed on this proxy!"))
            .getProvider();
    }
}
```

### Velocity API Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isAuthenticated(UUID uuid)` | `boolean` | Checks if a player UUID is authenticated on the proxy. |
| `getAuthenticatedPlayers()` | `Set<UUID>` | Returns an unmodifiable set of all currently authenticated player UUIDs. |
| `forceAuthenticate(Player player)` | `void` | Marks a player as authenticated and redirects them to the target server. |
| `forceDeauthenticate(Player player)` | `void` | De-authenticates a player and cancels their proxy session. |
| `isRegistered(String username)` | `CompletableFuture<Boolean>` | Asynchronously checks if a username exists in the auth database. |
| `isLimboEnabled()` | `boolean` | Checks if the embedded virtual Limbo lobby is active. |

---

## 6. Velocity Custom Events

On Velocity proxy networks, peyajAuth fires events via Velocity's `EventManager` (`@Subscribe`):

| Event Class | When It Fires |
| :--- | :--- |
| `VelocityPlayerAuthenticateEvent` | Fired when a proxy player successfully logs in or auto-authenticates. |
| `VelocityPlayerRegisterEvent` | Fired when a proxy player creates a new account password. |
| `VelocityPlayerLogoutEvent` | Fired when a proxy player logs out or is de-authenticated. |

### Velocity Listener Example:
```java
import com.velocitypowered.api.event.Subscribe;
import me.peyaj.peyajauth.api.event.VelocityPlayerAuthenticateEvent;
import me.peyaj.peyajauth.api.event.VelocityPlayerLogoutEvent;

public class VelocityAuthListener {

    @Subscribe
    public void onProxyLogin(VelocityPlayerAuthenticateEvent event) {
        System.out.println("Player " + event.getPlayer().getUsername() + " authenticated on proxy!");
    }

    @Subscribe
    public void onProxyLogout(VelocityPlayerLogoutEvent event) {
        System.out.println("Player " + event.getPlayer().getUsername() + " logged out.");
    }
}
```
