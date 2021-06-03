Effects can be placed on any location, you can place unlimited number of effects

[![TUTO](https://i.imgur.com/Qn3sGS4.png)](https://www.youtube.com/watch?v=uEjtHo8XWsg&list=PLl3zjDy9EZXOlSGR6Jbqk0cp0QD3bJoHl&index=6&ab_channel=CocoRaid)

# Create new effect

Simply use /pnc effect create <effect>. 
Then left-click to place the effect. 
Finally /pnc edit save. 

# Remove the effect

Don't save the edit, click to the trash item and then save. 
Or use /pnc edit start <effect>. 
To enter in edit mode with your specific effect name. 

# Start the effect

/pnc effect start <effect> <id>

# Stop the effect

/pnc effect stop <effect> <id>

# Configuration

Each effect have specificities 

```
dome:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -176.22593528525147
      y: 12.827969640457345
      z: 99.539226584636
      pitch: 31.586977
      yaw: 281.83914
    renderSpeed: 0
    rotation: false
    particle-option:
      type: end_rod
      direction: 0.0;0.0;0.0
      speed: 0.0
      amount: 0
    radius: 4
    depth: 0
    particleDensity: 0
    drawMode: false
    drawSpeed: 0.08
particle:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -192.53434339492233
      y: 17.370872067194462
      z: 105.93403245316136
      pitch: 20.117783
      yaw: 108.87903
    renderSpeed: 0
    rotation: false
    particle-option:
      type: end_rod
      direction: 0.0;0.0;0.0
      speed: 0.0
      amount: 0
  '1':
    location:
      ==: org.bukkit.Location
      world: world
      x: -178.032482904272
      y: 13.497523022521317
      z: 95.7565984168126
      pitch: 30.67427
      yaw: 194.8287
    renderSpeed: 0
    rotation: false
    particle-option:
      type: end_rod
      direction: 0.0;0.0;0.0
      speed: 0.0
      amount: 0
cube:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -197.1832860678947
      y: 13.101395486298813
      z: 96.86573154580617
      pitch: -0.31690425
      yaw: 219.27832
    renderSpeed: 0
    rotation: false
    particle-option:
      type: end_rod
      direction: 0.0;0.0;0.0
      speed: 0.0
      amount: 0
    radius: 5
    particleDensity: 0
```

Edit the config and use /pnc reload to apply

