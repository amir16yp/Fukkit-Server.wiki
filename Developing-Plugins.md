# Fukkit Server Plugins

This guide will walk you through creating a plugin for a Fukkit server using IntelliJ IDEA.

## Setting Up the Project

1. Create a new project in IntelliJ IDEA:
   - Use IntelliJ's build system (NOT Gradle or Maven)
   - Name your project as desired

2. Configure the server.jar dependency:
   - Go to File > Project Structure
   - Ensure your JDK version matches the JRE version running the server.jar (e.g., JDK 17)
   - Under Libraries, click the + button and select the server.jar you downloaded
   - Under Artifacts, click + > JAR > From modules with dependencies
   - Click OK, then remove 'Extracted 'server.jar'' from the output layout

## Writing Your Plugin

1. Main Class:
   - Rename the main class to your desired name
   - Remove the `public static void main(String[] args)` method
   - Extend the class from `JavaPlugin`

2. Key Methods:
   - `onEnable()`: Write your plugin initialization logic here
   - `onDisable()`: Add cleanup logic here (currently does nothing, but good practice)
   - `getName()`: Return the name of your plugin (displayed in `/pl` or `/plugins` command)

3. No Special Requirements:
   - No specific package name or plugin.yml needed
   - The main class must extend JavaPlugin for automatic detection

## Example Plugin Structure

```java
import com.fukkit.JavaPlugin;

public class SampleFukkitPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        // Initialization logic
    }

    @Override
    public void onDisable() {
        // Cleanup logic
    }

    @Override
    public String getName() {
        return "SamplePlugin";
    }
}
```

## Advanced Example: Welcome Message and Rules Command Plugin

This example demonstrates how to create a plugin with a welcome message and a rules command:

```java
import com.fukkit.API;
import com.fukkit.CommandSender;
import com.fukkit.JavaPlugin;
import com.fukkit.Player;
import com.fukkit.cpe.MessageType;
import com.fukkit.event.EventSystem;

public class SampleFukkitPlugin extends JavaPlugin implements EventSystem.Listener {

    private API api;

    @Override
    public void onEnable() {
        getPluginManager().registerEvents(this, this);
        api = API.getInstance();
        api.registerCommand("rules", this::handleRulesCommand, "*"); // * is a wildcard permission
    }

    private void handleRulesCommand(CommandSender commandSender, String[] args) {
        if (commandSender instanceof Player) {
            commandSender.sendMessage("Rules:");
            commandSender.sendMessage("1. No griefing");
            commandSender.sendMessage("2. Don't be disruptive");
        } else {
            commandSender.sendMessage("These rules are for players, not server admins!");
        }
    }

    @Override
    public void onDisable() {
        // Cleanup operations
    }

    @EventSystem.EventHandler
    public void onPlayerJoin(EventSystem.PlayerJoinEvent event) {
        Player player = event.getPlayer();
        String privateWelcomeMessage = "Welcome, " + player.getName() + "!";
        String publicWelcomeMessage = player.getName() + " has joined. We now have " + api.getOnlinePlayers().size() + " players online.";
        player.sendSpecialMessage(privateWelcomeMessage, MessageType.ANNOUNCEMENT);
        api.sendSpecialMessage(publicWelcomeMessage, MessageType.STATUS_1);
    }

    @Override
    public String getName() {
        return "SamplePlugin";
    }
}
```

This example showcases:
- Registering event listeners
- Creating custom commands
- Handling player join events
- Sending different types of messages

Feel free to explore the API further using IntelliJ's autocompletion and documentation features.
