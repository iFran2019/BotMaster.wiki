## 📦 About Plugin Creation

The 3 files are essential for the normal functioning of a plugin, one for it to register correctly, another for starting the plugin and another for handling the commands.

### 📃 Main.java (i.fran2019.Test.Main)

This file defines the main class of the plugin, which extends from a base `Plugin` class. This main class is responsible for initializing the plugin and managing its lifecycle, such as enabling and disabling the plugin.

**Code:**
```java
package i.fran2019.Test;

import i.fran2019.BotMaster.API.implementations.Plugin;
import i.fran2019.BotMaster.BotMaster;
import i.fran2019.Test.Commands.TestCMD;
import lombok.Getter;

@Getter
public class Test extends Plugin {
    private final Test test = this;

    public Test(BotMaster botMaster, String name, String description) {
        super(botMaster, name, description);
    }

    // Enabling Logic
    @Override
    public void onEnable() {
        // Registering Command
        getBotMaster().getCommandManager().registerCommand(new TestCMD("test2" /* Command Name */));
        getLogger().info("Plugin Loaded");
    }

    // Disabling Logic
    @Override
    public void onDisable() {
        getLogger().info("Plugin Disabled");
    }
}
```

### 📃 TestCMD.java (i.fran2019.Test.Commands.TestCMD)

This file defines a specific command for the plugin. Commands are functionalities that users can execute.

**Code:**
```java
package i.fran2019.Test.Commands;

import i.fran2019.BotMaster.API.annotations.CommandOption;
import i.fran2019.BotMaster.API.implementations.Command;
import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent;
import net.dv8tion.jda.api.interactions.commands.OptionType;

public class TestCMD extends Command {
    public TestCMD(String name) {
        super(name);
    }

    // Creating new command option
    @CommandOption(
            name = "Option1",
            description = "useless",
            required = true,
            type = OptionType.STRING,
            choices = {"Test|test", "Test2|test2", "Test4"}
    )
    String option1;

    // onExecuting command logic
    @Override
    public void onExecute(SlashCommandInteractionEvent e) {
        // Send Response
        e.reply("Hello from the Test command! Output: " + option1).queue();
    }
}
```

### 📃 bot.yml (Resources Folder)

This is a configuration file in YAML format that contains basic information about the plugin. This file is used by the system to load and identify the plugin.

**Code:**
```yml
main: i.fran2019.Test.Test
name: TestPlugin
description: TestDescription
```

Example Template: [Template](https://github.com/iFran2019/BotMaster-TestPlugin)