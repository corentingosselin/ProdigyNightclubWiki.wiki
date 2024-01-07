# AutoMode 

it's one of the most important feature, because the plugin will automatically choose effects, projectors rotations, visuals to create unique show automatically.

Just configure the automode.yml:    

preferedGroupRotations section helps the automode to chose which rotation can be selected on a specific group.   
preferedEffectOptions section has 2 parts:   
 - The group part helps the automode to chose which effect are allowed to be played.
 - The ids part mentions only effect type because it select random one. For example id 73 actionpoint will only play lightning effect. If there are multiple lightning effect in the configuration, it will take a random one.

```
preferedGroupRotations:
  left_right_top:
  - random_slow
  - upAndDown
  - leftAndRight
  - waveYawAxis_fast
  - random_fast
  - fixed_down
  scene_center:
  - random_slow
  - upAndDown
  - leftAndRight
  - waveYawAxis_fast
  - random_fast
  - fixed_down
  scene_top:
  - random_slow
  - upAndDown
  - leftAndRight
  - waveYawAxis_fast
  - random_fast
  - fixed_down
  left_right_down:
  - random_slow
  - upAndDown
  - leftAndRight
  - waveYawAxis_fast
  - random_fast
  - fixed_down
  top:
  - random_slow
  - upAndDown
  - leftAndRight
  - waveYawAxis_fast
  - random_fast
  - fixed_down

preferedEffectOptions:
  group:
    scene:
      - smoke
      - end-rod-explosion
    left_right_scene:
      - cyclone-sonic
  ids:
    lightning: '73'
    dragon: '73,70'
    pyramid: '69'
    cube: '69'
    dome: '69'
    cyclone: '73,70'
    sphere: '69'

disabledVisuals:
    - randomparticle
    - moongravity
```

And use /pnc nightclub automode 