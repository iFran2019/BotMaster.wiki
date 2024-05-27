### Plugins Creation

## Main.java (i.fran2019.Test.Main)

```java
package i.fran2019.Test;

import i.fran2019.BotMaster.API.implementations.Plugin;
import i.fran2019.BotMaster.BotMaster;
import i.fran2019.Test.Commands.TestCMD;
import lombok.Getter;

@Getter public class Test extends Plugin {
    private final Test test = this;

    public Test(BotMaster botMaster, String name, String description) {
        super(botMaster, name, description);
    }

    //Enabling Logic
    @Override
    public void onEnable() {
        //Registering Command
        getBotMaster().getCommandManager().registerCommand(new TestCMD("test2" /*CommandName*/));
        getLogger().info("Plugin Loaded");
    }

    //Disabling Logic
    @Override
    public void onDisable() {
        getLogger().info("Plugin Disabled");
    }
}
```

## TestCMD.java  (i.fran2019.Test.Commands.TestCMD)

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

    //Creating new command option
    @CommandOption(
            name = "Option1",
            description = "useless",
            required = true,
            type = OptionType.STRING,
            // They can be in those two formats. In the last example, there is only the Value and the name is the same.
            // choices = {"NAME|VALUE", "NAME"}
            choices = {"Test|test", "Test2|test2", "Test4"}
    )
    String option1;

    //onExecuting command logic
    @Override
    public void onExecute(SlashCommandInteractionEvent e) {
        //Send Response
        e.reply("¡Hola desde el comando Test! Output: "+option1).queue();
    }
}
```

## bot.yml (Resources Folder)

```yml
main: i.fran2019.Test.Test
name: TestPlugin
description: TestDescription
```

Example Template: [Template](https://github.com/iFran2019/BotMaster-TestPlugin)