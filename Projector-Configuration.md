```
'0':
  location:
    ==: org.bukkit.Location
    world: world
    x: -193.50015586337204
    y: 11.527555330846475
    z: 105.30742106345244
    pitch: 12.749793
    yaw: 122.67857
  default-laserType: GUARDIAN
  default-laserDistance: 30.0
  particle-option:
    type: end_rod
    direction: 0.0;0.0;0.0
    speed: 0.0
    amount: 0
'1':
  location:
    ==: org.bukkit.Location
    world: world
    x: -189.07383710950148
    y: 11.527555330846475
    z: 101.35619548073733
    pitch: 12.599783
    yaw: 103.32854
  default-laserType: GUARDIAN
  default-laserDistance: 30.0
  particle-option:
    type: end_rod
    direction: 0.0;0.0;0.0
    speed: 0.0
    amount: 0

```

This is `projector.yml` inside each nightclub folder created

You can change `default-distance` if you need a further beam

# Laser types

* GUARDIAN

The guadian is the classic types of laser you can use

* DRAGON

The dragon is a bit glitched because of vanilla features

* PARTICLE

This is a special section  
You can get more information for particle-option [here](https://github.com/corentingosselin/ProdigyNightclubWiki/wiki/ParticleOption)


# Default direction

When the projector is toggled on  
It needs a default direction where to look at  
You can change this direction with yaw and pitch

```projectors:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -36.64874124814787
      y: 75.13339545380627
      z: 518.0892830505735
      pitch: -7.7999997 <<<<<<<<<<<< HERE
      yaw: 3.449585 <<<<<<<<<< HERE
```

