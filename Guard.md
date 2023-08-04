The guard !  

![image](https://github.com/corentingosselin/ProdigyNightclubWiki/assets/8132994/0453e318-14ab-4daa-94d1-675b4ad32f16)


# Getting start

The guard has a special permission to bypass kick: 'pnc.guard.bypass'

Place your first guard where you want with: `/pnc staff create guard`.  
You can place as many guard as you need. 

# Example configuration

```
guard:
  '0':
    location:
      ==: org.bukkit.Location
      world: nightclub
      x: 183.45581383871533
      y: 81.0
      z: 280.589357218243
      pitch: 3.8540597
      yaw: -1.4247437
    enable: true
    skin:
      texture: ewogICJ0aW1lc3RhbXAiIDogMTY1Mjg5NjcyODEwOCwKICAicHJvZmlsZUlkIiA6ICI3ZGEyYWIzYTkzY2E0OGVlODMwNDhhZmMzYjgwZTY4ZSIsCiAgInByb2ZpbGVOYW1lIiA6ICJHb2xkYXBmZWwiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjgzODk2ZGNkMTQ5NDhhOTU0NGNjZGVhYmE5NTRlOGRjZTEyZTcyNjhlOTMxMjFhMDcxMWM3YjE3NTdiYzU0NSIKICAgIH0KICB9Cn0=
      signature: cMbMCkSx1CEmu+mvij8nzuP3zC2ABI+llJsW3EPkwdd0jOIYJAc0R41AHGls+tGwJjFBkAVWop33vlmtqqYnaPbkvoxKaNEXAqjyvktpr9LBIIA/PSPrXCVCISrTszchK6u/Pr4eY8/n4cNCyxEGvGjOJ+jyWcN++1vP2M7rnjGgQazoTvVpF9UVJws05SIQiv1wOhL2W8+dgc1ZiFBkj+IYEBJJopaQq5uFwZ4toXRtziLW9BotAm3RSPdK1ZmSMUC3VUtKuNCqYpscPOlLHshxHWI8a3tTcpDS2qquYHSj3myE+Ea7YWwNRkshBGqXsXjbMPc3JhFlc/depOAI/Dt40vXbuI5+ejA4yi+L2FddwefsVZsmEIl1n1prrO7IXYCNdne6lImsdh+jbaZ1BbhJedx7z5m+f5viKwroxkvJ7pE+8mL5hYOE1JOGEnIbYrFhFZuH02VMpZlOONbVI4esaH0by6zdpwPZ7bwWKJkb1YY5mj/Ka59AswsotAoeXZmlGHKHBPHhYXZTDBcYW32KM5s4EWuq5krlglaj9Xtjsdh3dIpxH7ZSGJNNYw5XoCE4CPWiAW+xdi3G2a8VU9IRoShq1YIigIwZ6iRi1Q+7Ens+2RMOvoyil0MyCZleYbqqQzg1jxawin8CvbgAeFH1EY4uHXB5Brv/myANyyA=
    maxDistanceDetectPlayers: 5.0
    maxDistanceBeforePush: 2.0
``` 


# Custom skin

Yes custom skin need you to config.  
You can find the texture and signature in website like [mineskin](https://mineskin.org/).  
Upload your skin and get the values.  
Then reload with `/pnc reload`    

# Field details


* `max distance detection` make players detectable in a specific distance for the guard to look at him.  

* `maxDistanceBeforePush` same but for ejecting the player 




