```projectors:
  '0':
    location:
      ==: org.bukkit.Location
      world: world
      x: -36.64874124814787
      y: 75.13339545380627
      z: 518.0892830505735
      pitch: -7.7999997
      yaw: 3.449585
    default-distance: 30.0
    default-laserType: DRAGON
  '1':
    location:
      ==: org.bukkit.Location
      world: world
      x: -41.304096265640915
      y: 75.07899777493256
      z: 518.8246644729284
      pitch: -10.353181
      yaw: 355.94824
    default-distance: 30.0
    default-laserType: GUARDIAN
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
Right now the particle is only `FLAME`
You will be able to configure in a next update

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

