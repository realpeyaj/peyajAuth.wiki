# Developer API Guide

peyajAuth provides a lightweight public API for both **Paper/Folia** servers and **Velocity** proxy networks. External plugins can query authentication/premium/Bedrock status, listen to auth events, and trigger programmatic logins.

---

## 1. Adding peyajAuth API to Your Project

### Option A: Via JitPack (Recommended)

#### Gradle Kotlin DSL (`build.gradle.kts`)
```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.realpeyaj:peyajauth-api:1.9.2-hotfix")
}
```

#### Gradle Groovy DSL (`build.gradle`)
```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.realpeyaj:peyajauth-api:1.9.2-hotfix'
}
```

#### Maven (`pom.xml`)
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
        <version>1.9.2-hotfix</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Option B: Via Local JAR

Download `peyajAuth-API-1.9.2-hotfix.jar` into your project's `libs/` folder:

```kotlin
dependencies {
    compileOnly(files("libs/peyajAuth-API-1.9.2-hotfix.jar"))
}
```

---

## 2. Declaring Plugin Dependencies

### Paper / Folia (`plugin.yml`)
```yaml
depend: [peyajAuth]
# Or softdepend if optional:
# softdepend: [peyajAuth]
```

### Velocity (`@Plugin`)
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

## 3. Paper API

### Obtaining the API Instance
```java
import me.peyaj.peyajauth.api.PeyajAuthAPI;
import me.peyaj.peyajauth.api.PeyajAuthProvider;
import org.bukkit.Bukkit;

// Direct singleton (recommended)
PeyajAuthAPI api = PeyajAuthAPI.getInstance();

// Or via provider / Bukkit ServicesManager
PeyajAuthAPI api2 = PeyajAuthProvider.get();
PeyajAuthAPI api3 = Bukkit.getServicesManager().load(PeyajAuthAPI.class);
```

### Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isAuthenticated(Player player)` | `boolean` | Returns `true` if the player is authenticated. |
| `isPremium(Player player)` | `boolean` | Returns `true` if verified via Mojang online-mode. |
| `isBedrockPlayer(Player player)` | `boolean` | Returns `true` if connected via Floodgate or Geyser. |
| `login(Player player)` | `void` | Marks the player authenticated and lifts restrictions. |
| `forceLogin(Player player)` | `void` | Alias for `login(player)`. |
| `logout(Player player)` | `void` | Ends the active session and re-applies restrictions. |
| `register(Player player, String password)` | `void` | Registers an account with the given password and logs them in. |
| `unregister(Player player)` | `void` | Deletes the player's account and logs them out. |

---

## 4. Paper Custom Events

All Paper events inherit from `org.bukkit.event.player.PlayerEvent` and are fired on the appropriate player/server thread (Folia-safe).

| Event Class | When It Fires |
| :--- | :--- |
| `PlayerAuthenticateEvent` | Player completes login or auto-login bypass. |
| `PlayerRegisterEvent` | New account registration succeeds. |
| `PlayerLogoutEvent` | Player logs out or is force-logged out. |
| `PlayerFailedLoginEvent` | Incorrect password or failed captcha. |
| `PlayerPasswordChangeEvent` | Account password is changed or set. |
| `PlayerPremiumLoginEvent` | Verified Mojang account auto-authenticates. |

```java
import me.peyaj.peyajauth.event.PlayerAuthenticateEvent;
import me.peyaj.peyajauth.event.PlayerRegisterEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyAuthListener implements Listener {
    @EventHandler
    public void onLogin(PlayerAuthenticateEvent event) {
        event.getPlayer().sendMessage("Welcome back!");
    }

    @EventHandler
    public void onRegister(PlayerRegisterEvent event) {
        event.getPlayer().sendMessage("Account registered!");
    }
}
```

---

## 5. Velocity API

### Obtaining the Velocity API Instance
```java
import com.google.inject.Inject;
import com.velocitypowered.api.proxy.ProxyServer;
import me.peyaj.peyajauth.api.PeyajAuthVelocityAPI;

public class VelocityHook {
    private final PeyajAuthVelocityAPI api;

    @Inject
    public VelocityHook(ProxyServer server) {
        this.api = server.getServicesManager()
            .query(PeyajAuthVelocityAPI.class)
            .orElseThrow(() -> new IllegalStateException("peyajAuth is not installed!"))
            .getProvider();
    }
}
```

### Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isAuthenticated(UUID uuid)` | `boolean` | Checks if a player UUID is authenticated on the proxy. |
| `getAuthenticatedPlayers()` | `Set<UUID>` | Unmodifiable set of authenticated player UUIDs. |
| `forceAuthenticate(Player player)` | `void` | Marks the player authenticated and routes them to the target server. |
| `forceDeauthenticate(Player player)` | `void` | De-authenticates the player and cancels their proxy session. |
| `isRegistered(String username)` | `CompletableFuture<Boolean>` | Asynchronously checks if an account exists. |
| `isLimboEnabled()` | `boolean` | Checks whether the embedded NanoLimbo void is active. |

---

## 6. Velocity Custom Events

| Event Class | When It Fires |
| :--- | :--- |
| `VelocityPlayerAuthenticateEvent` | Proxy player logs in or auto-authenticates. |
| `VelocityPlayerRegisterEvent` | Proxy player registers a new account. |
| `VelocityPlayerLogoutEvent` | Proxy player logs out or is force-logged out. |

```java
import com.velocitypowered.api.event.Subscribe;
import me.peyaj.peyajauth.api.event.VelocityPlayerAuthenticateEvent;
import me.peyaj.peyajauth.api.event.VelocityPlayerLogoutEvent;

public class VelocityAuthListener {
    @Subscribe
    public void onProxyLogin(VelocityPlayerAuthenticateEvent event) {
        System.out.println(event.getPlayer().getUsername() + " authenticated on proxy.");
    }

    @Subscribe
    public void onProxyLogout(VelocityPlayerLogoutEvent event) {
        System.out.println(event.getPlayer().getUsername() + " logged out.");
    }
}
```
