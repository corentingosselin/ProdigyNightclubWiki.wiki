# AutoMode 

it's one of the most important feature, because the plugin will automatically choose effects, projectors rotations, visuals to create unique show automatically.

Just configure the automode.yml:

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
```

And use /pnc nightclub automode 