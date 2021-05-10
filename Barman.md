The barman !  

![](https://media4.giphy.com/media/ZfHuheuIqBRKx2ugT5/giphy.gif?cid=790b76118254b4130c312d0dccd83fe5657671aa80cb09fb&rid=giphy.gif&ct=g)

# Getting start

Place your first barman where you want with: `/pnc staff create barman`.  
You can place as many barman you need. 

# Example configuration

```
barman:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -170.46590187391863
      y: 67.0
      z: 89.34556248353661
      pitch: -1.0497679
      yaw: 180.30344
    enable: true
    skin:
      texture: ewogICJ0aW1lc3RhbXAiIDogMTYyMDQ3MzkxMTA3MywKICAicHJvZmlsZUlkIiA6ICI0ZTMwZjUwZTdiYWU0M2YzYWZkMmE3NDUyY2ViZTI5YyIsCiAgInByb2ZpbGVOYW1lIiA6ICJfdG9tYXRvel8iLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvM2RhNmU3NGE1NDg1OTA3NDhiMWQ3NWYyMGI4MzNjMTliY2I0YWIwMTUzMGFkZGVmMTEyOTJlOTVkYjVmYWFiMiIKICAgIH0KICB9Cn0=
      signature: ldCVGyr+vesT6SQjwsB6CDY7SA5ZwGdkc3L/3TlAQCMQhWb6B1sKVk8fMyB8Tq8Dhmb09VQHFRwLgqpbi9cc+C3cEREKf+Eltz9chCkZ8OLfWUA7D+2hb0bdmPvtmqUR1JC9hdSPvr1R2VsJO0W/Rii2f3Us8LuBAssEOvliDeT6d0xSRieAWd/vvE2Dse04+x3bSr2B66Y1IGRXZYs2uHlLJM2tHWF/dM5ftFUYnsC3PnZxXmRv8a1+3w/1kvKMLf8fqNKF5iWTCTWiyI749zFonNQ1PSuPzN2nn9eXvHyW2UxWEcKGd46d9+pxLu1GJmvlui8xE1yqkG8TY5od9OrsvMGB75wYv2s3s8jc/uj7mqBInTllPeWW+wd9FIAwMO/bTFsZR/eGe/L7Eewmp4rbwgh6uFgaDzc5mQ7K6DH8HNQA3FTDw3vbRkkaJOhwIfmkwfhwGZFdYb1NEAhFA5V2vlaUDyexkSGUOTax12yinL8/qdj4gUSnONMmrYmpCzQsxuGcO+AW5Y0eQfOosRcpI2pIApjTLkliGzUUX2D8J4+4U5qTwK0efmco5TkXckLa/D29YRI/RuDyKHvATJlH1C3CwD6C4qfbsq0ZkDYI5DLeppKWZy5rrNkHRfIOrPyMF4pKvi0WHVjn647bWML94LYSE1MP0kjXUbWe6LA=
    dropInterval: 1
    maxDistanceDetectPlayers: 5.0
    cooldownPerPlayer: 10
    maxCocktailInventory: 1
    despawnItem: 20
    giveMode: BAR
``` 


You **don't** need to **change** most field of this configuration  
You can use `/pnc staff barman set <field> <nightclub> <barmanID>`.  
to update the field directly in game without plugin reloading.  

# Custom skin

However yes custom skin need you to config.  
You can find the texture and signature in website like [mineskin](https://mineskin.org/).  
Upload your skin and get the values.  
Then reload with `/pnc reload`    

# Field details

* `drop interval` is useful if you don't want the barman to spam potion for each players. 

* `max distance detection` make players detectable in a specific distance for the barman.  

* `cooldown per player` each player will get a cooldown so the barman will not throw a cocktail for that player. 

However this is not preventing players from picking cocktails. 

* `max cocktail inventory` the barman will not drop a cocktail if the player already have the cocktail amount you define. 

However this is not preventing player to pickup cocktail dropped for another one. 

* `despawn item` time before item to despawn.  

#### And finally the `give mode` section

You can use PLAYER or BAR. 

### PLAYER MODE

This mode makes the barman drop the cocktail in direction of the player. 

![](https://media4.giphy.com/media/n6WExMyoWc5OeFdTKv/giphy.gif?cid=790b761168db39584bd6bfb4a90723e7cb6de930f086a2bd&rid=giphy.gif&ct=g)

### BAR MODE

This mode makes the barman just drop the cocktail 1 block front of his direction. 

![](https://media4.giphy.com/media/ZfHuheuIqBRKx2ugT5/giphy.gif?cid=790b76118254b4130c312d0dccd83fe5657671aa80cb09fb&rid=giphy.gif&ct=g)





