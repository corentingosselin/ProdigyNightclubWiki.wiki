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
import org.bukkit.util.Vector;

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
            String nightclub = api.getNightclubAPI().getNightclubs()[0];
            Vector dir = player.getLocation().getDirection();
            // turn projector on
            api.getProjectorAPI().turn(nightclub,0,true);
            // then instant target
            api.getProjectorAPI().instantTarget(nightclub,0, dir.getX(),dir.getY(),dir.getZ());
            player.sendMessage("done");
        }
        return true;
    }
}

``` 

# Nightclub API

```
package fr.prodigynightclub.api;

import java.util.List;

public interface NightclubAPI {

    String[] getNightclubs();
    List<String> getNightclubList();

}
```

# ProjectorAPI

```
package fr.prodigynightclub.api;

import fr.cocoraid.prodigynightclub.nightclub.projector.Projector;

import javax.annotation.Nullable;
import java.util.List;
import java.util.Set;

public interface ProjectorAPI {

    enum LaserType {
        GUARDIAN,
        DRAGON,
        PARTICLE
    }

    void turn(String nightclub, int projectorID, boolean on);
    void toggle(String nightclub, int projectorID);

    void instantTarget(String nightclub, int projectorID, double xRotation, double yRotation, double zRotation);
    void target(String nightclub, int projectorID, double xRotation, double yRotation, double zRotation, int time, @Nullable Projector.ProjectorReachTargetCallBack callback);

    void instantTarget(String nightclub, String projectorGroup, double xRotation, double yRotation, double zRotation);
    void target(String nightclub, String projectorGroup, double xRotation, double yRotation, double zRotation, int time, @Nullable Projector.ProjectorReachTargetCallBack callback);

    void instantTarget(String nightclub, int[] projectors, double xRotation, double yRotation, double zRotation);
    void target(String nightclub, int[] projectors, double xRotation, double yRotation, double zRotation, int time,  @Nullable Projector.ProjectorReachTargetCallBack callback);

    void setDistance(String nightclub, int projectorID, int distance);

    void setLaserType(String nightclub, int projectorID, LaserType laserType);


    void startRotation(String nightclub, String rotation, int projectorID);
    void startRotation(String nightclub, String rotation, String projectorGroup);
    void startRotation(String nightclub, String rotation, int[] projectors);

    void stopRotation(String nightclub, int[] projectors);
    void stopRotation(String nightclub, int projectorID);
    void stopRotation(String nightclub, String projectorGroup);


    Set<String> getRotations(String nightclub);
    int[] getProjectors(String nightclub);

    double[] getProjectorLocation(String nightclub, int projectorID);
}

```


# TicketAPI

```
package fr.prodigynightclub.api;

import fr.cocoraid.prodigynightclub.manager.api.exceptions.EventNotFoundException;

import java.util.UUID;

public interface TicketAPI {

    void giveTicket(String event, UUID uuid) throws EventNotFoundException;
    boolean purchaseTicket(String event, UUID uuid) throws EventNotFoundException;
    void removeTicket(String event, UUID uuid, boolean refund) throws EventNotFoundException;

}
```