The Moving Staff !  

![image](https://github.com/corentingosselin/ProdigyNightclubWiki/assets/8132994/74ae9907-63d4-4204-b8c9-01f091edd74f)


# Getting start

Place your first guard where you want with: `/pnc staff create dj/dancer <armorpattern>`.  
You can place multiple dancers and multiple djs

The only difference between dj and dancer is movement, dj has special movement to look like a real dj.

# Example configuration

```
dj:
  '0':
    location:
      ==: org.bukkit.Location
      world: nightclub
      x: 213.5305176332042
      y: 84.0
      z: 290.0157259111709
      pitch: 5.5500875
      yaw: 0.5994568
    enable: true
    default-armor-pattern: default
dancer:
  '0':
    location:
      ==: org.bukkit.Location
      world: nightclub
      x: 235.45560651063
      y: 83.0
      z: 279.8414492482047
      pitch: 2.8499813
      yaw: 1.5013833
    enable: true
    default-armor-pattern: default
``` 


# Custom skin

You can have custom armor by using armor pattern.
To do so, just place an armorstand and add any armor pattern you would like, you can let the head empty to add the texture later or use a plugin like custom head.
Then use /pnc armorpattern save, the armor_pattern.yml is now saved, you can update the texture inside this config file and use /pnc reload.

You can find head textures here: https://minecraft-heads.com/custom-heads/humanoid/24673-cozmo
Take the value section on the bottom of the page.

Example of pattern config file:

```
purple_dj:
  head_texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjAxYmRhMGM1OThjYThlNjIyYjU3YWUxNWI4ZGVjZjdkNjdhZWRiYzM0MTA4MDZmNjljZmNmZTBiYjRiYTc3MSJ9fX0=
  equipments:
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_BOOTS
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:amethyst
        pattern: minecraft:spire
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_LEGGINGS
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:amethyst
        pattern: minecraft:spire
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_CHESTPLATE
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:amethyst
        pattern: minecraft:spire²
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: PLAYER_HEAD
    meta:
      ==: ItemMeta
      meta-type: SKULL
      skull-owner:
        ==: PlayerProfile
        uniqueId: ce49108e-fcfb-48b1-85de-252966dfc453
        properties:
        - name: textures
          value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjAxYmRhMGM1OThjYThlNjIyYjU3YWUxNWI4ZGVjZjdkNjdhZWRiYzM0MTA4MDZmNjljZmNmZTBiYjRiYTc3MSJ9fX0=
  left_hand:
    ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: AIR
  right_hand:
    ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: AIR
daft_punk:
  head_texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMzQzNWI2MmM4M2I1MzY0NjA0NWQyMjY4NWRkYWFjOTQzNjk1MzNlNzhhMDJkYmM3YmM2Y2ZhODhmOSJ9fX0=
  equipments:
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_BOOTS
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:copper
        pattern: minecraft:silence
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_LEGGINGS
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:copper
        pattern: minecraft:silence
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: NETHERITE_CHESTPLATE
    meta:
      ==: ItemMeta
      meta-type: ARMOR
      trim:
        material: minecraft:copper
        pattern: minecraft:silence
  - ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: PLAYER_HEAD
    meta:
      ==: ItemMeta
      meta-type: SKULL
      skull-owner:
        ==: PlayerProfile
        uniqueId: ce49108e-fcfb-48b1-85de-252966dfc453
        properties:
        - name: textures
          value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMzQzNWI2MmM4M2I1MzY0NjA0NWQyMjY4NWRkYWFjOTQzNjk1MzNlNzhhMDJkYmM3YmM2Y2ZhODhmOSJ9fX0=
  left_hand:
    ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: AIR
  right_hand:
    ==: org.bukkit.inventory.ItemStack
    v: 3465
    type: AIR
```

### Play the dj / dancers.  

By default moving staff are not spawned,   
 
You can only play them with /pnc staff play <DJ/DANCER> <id> <armor_pattern>.  
You can stop with /pnc staff stop <DJ/DANCER> <id>.  

You can start multiple dancers using /pnc staff play dancers <ids> <armor_pattern>.   
<ids> is for example 0,1,2,3 ect



