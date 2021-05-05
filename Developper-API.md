There is no maven right now, it's coming !

# Use case example

You can use the api like example below:

```
package fr.cocoraid.test;

import fr.cocoraid.prodigynightclub.ProdigyNightclub;
import fr.prodigynightclub.api.ProdigyNightclubAPI;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public class Test extends JavaPlugin implements Listener {

    private static Test instance;
    private ProdigyNightclubAPI api;
    @Override
    public void onEnable() {
        this.api = ProdigyNightclub.getInstance().getProdigyNightclubAPI();
    }

    @Override
    public void onDisable() {
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (sender instanceof Player) {
            Player player = (Player) sender;
            api.getProjectorAPI().ect...
            player.sendMessage("done");
        }
        return true;
    }
}
``` 
