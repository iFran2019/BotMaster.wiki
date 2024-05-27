Claro, aquí tienes los códigos como bloques de spoiler con un poco de espacio entre ellos:

<details>
<summary>📃 Main.java (i.fran2019.Test.Main)</summary>

```java
package i.fran2019.Test;

import i.fran2019.BotMaster.API.implementations.Plugin;
import i.fran2019.BotMaster.BotMaster;
import i.fran2019.Test.Commands.TestCMD;
import lombok.Getter;

@Getter
public class Test extends Plugin {
    // Reference to the current instance of the plugin
    private final Test test = this;

    // Constructor to initialize the plugin with its name and description
    public Test(BotMaster botMaster, String name, String description) {
        super(botMaster, name, description);
    }

    // Called when the plugin is enabled
    @Override
    public void onEnable() {
        // Registering the command with the command manager
        getBotMaster().getCommandManager().registerCommand(new TestCMD("test2" /* Command Name */));
        // Logging that the plugin has been loaded
        getLogger().info("Plugin Loaded");
    }

    // Called when the plugin is disabled
    @Override
    public void onDisable() {
        // Logging that the plugin has been disabled
        getLogger().info("Plugin Disabled");
    }
}
```
</details>

<details>
<summary>📃 TestCMD.java (i.fran2019.Test.Commands.TestCMD)</summary>

```java
package i.fran2019.Test.Commands;

import i.fran2019.BotMaster.API.annotations.CommandOption;
import i.fran2019.BotMaster.API.implementations.Command;
import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent;
import net.dv8tion.jda.api.interactions.commands.OptionType;

public class TestCMD extends Command {
    // Constructor to initialize the command with its name
    public TestCMD(String name) {
        super(name);
    }

    // Creating a new command option with predefined choices
    @CommandOption(
            name = "Option1",
            description = "useless",
            required = true,
            type = OptionType.STRING,
            choices = {"Test|test", "Test2|test2", "Test4"}
    )
    String option1;

    // Logic to be executed when the command is run
    @Override
    public void onExecute(SlashCommandInteractionEvent e) {
        // Sending a response message to the user
        e.reply("Hello from the Test command! Output: " + option1).queue();
    }
}
```
</details>

<details>
<summary>📃 bot.yml (Resources Folder)</summary>

```yaml
main: i.fran2019.Test.Test
name: TestPlugin
description: TestDescription
```
</details>

<details>
<summary>Example Template</summary>

Para un ejemplo completo, consulta el repositorio [BotMaster-TestPlugin](https://github.com/iFran2019/BotMaster-TestPlugin).

Siguiendo esta documentación, puedes asegurarte de que tu plugin esté registrado correctamente, se inicie adecuadamente y maneje los comandos de manera eficiente.
</details>

¡Listo! ¿Hay algo más en lo que pueda ayudarte?