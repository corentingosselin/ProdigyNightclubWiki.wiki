[![TUTO](https://i.imgur.com/8Sa52b8.png)](https://www.youtube.com/watch?v=qONRfaHZUeI&list=PLl3zjDy9EZXOlSGR6Jbqk0cp0QD3bJoHl&index=4&ab_channel=CocoRaid)


This is an example of rotation file for a specific nightclub `rotation.yml`:

```
# Examples:
upAndDown:
  path:
    speed: 20
    targets:
      - "0;-60"
      - "0;60"
  repeat:
    amount: 10
    mode: LOOP


waves:
  path:
    speed: 2
    targets:
      - "-60;0"
      - "60;0"
  repeat:
    amount: -1
    mode: LOOP

```

# Informations

Each nightclub have its own rotation file
You can create your rotations with this template:  

```
rotationName:
  path:
    speed: -1 
    targets:
      - "yaw;pitch" 
      - "x;y;z"  
      - "minYaw;maxYaw;minPitch;maxPitch" 
  repeat:
    amount: -1 
    mode: LOOP/REVERSE
````

Let's explain each section:

### Speed

> The speed is `tick`  
> `-1` means the speed is really fast, maybe too fast for most of case.  
> You need an important amount of targets if you want to use this speed  

### Targets

Targets have 3 different types

1. yaw;pitch `example 0;50`  
 The laser will target at yaw 0 and pitch 50  

2. x;y;z `example 100;55;-10`  
 The laser will target in the direction of this location  

3. minYaw;maxYaw;minPitch;maxPitch `example -60;60;-10;100`  
 The laser will target a random direction between yaw -60 60 and pitch -10 100  

### Repeat

`amount` is the number of repetition, when it reaches the amount, the rotation will stop  

Repeat have 2 different modes  

LOOP  
> When it reaches the latest target point  
> the laser will start again to the first point  

REVERSE  
> When it reaches the latest target point  
> the projector will target the points going down and vice versa when reaching the end  

# Commands

Once you have created a rotation you can use `/pnc reload`  
to load your new rotation and use it  

All rotation commands:  

### Rotate projector in a specific direction  

This command is only valid if you are inside the nightclub:  
* `/pnc projector rotate [projectorId/group/projectorIds]`

If you are not inside or you want to execute this command via console:  
* `/pnc projector rotate [nightclubName] [projectorId/group/projectorIds]`

> You can apply that principle for each commands that require a nightclub

#### You need help for `[projectorId/group/projectorIds]` params ?  

Here is some examples:  
    - `/pnc projector rotate nightclubName 0`  
    - `/pnc projector rotate nightclubName groupname`  
    - `/pnc projector rotate nightclubName 0,1,2`  

### Start projector

* `/pnc projector start [projectorId/group/projectorIds]`


### Stop projector

* `/pnc projector stop [projectorId/group/projectorIds]`


### Toggle projector

* `/pnc projector toggle [projectorId/group/projectorIds]`


### Start projector rotation

* `/pnc projector rotation [rotationName] [projectorId/group/projectorIds]`
`[rotationName]` this could be the name you created in `rotation.yml`

### Stop projector rotation

This command will exclude a projector/group/projectors  
If you exclude 1 projector from a rotation, the rotation of others projectors will still run
* `/pnc projector rotation stop [projectorId/group/projectorIds]`









