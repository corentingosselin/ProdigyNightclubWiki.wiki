Here is the most important part of prodigynightclub !  

This is a scenario example automatically generated `example_scenario.json`

```
{
  "end": 200,
  "frames": [
    {
      "time": 0,
      "projectorActions": [
        {
          "projectors":"front",
          "distance":10,
          "laserType":"GUARDIAN",
          "rotation": {
            "name":"upAndDown"
          }
        }
      ]
    },


    {
      "time": 100,
      "projectorActions": [
        {
          "duration": 60,
          "projectors":"right",
          "rotation": {
            "name":"test"
          }
        },
          {
          "projectors":"front",
          "distance":10,
          "laserType":"DRAGON",
          "rotation": {
            "name":"upAndDown"
          }
        }
      ]
    }
  ]
}
```

You can create unlimited scenario inside `prodigynightclub/nightclubs/your_nightclub/scenario`  
A scenario is a simple file able to start animations by a timeline.  
So you can ***schedule*** a concert in advance without executing any command !  
Right now you can only apply projector actions, but in future updates you will get many more  

In this example scenario:  
* We have 2 frames  
* The first frame starts at 0 tick and starts 1 rotation
* The second frame starts at 100 ticks and starts 2 rotations
* The scenario duration is 160 ticks (8 seconds), so after that everything is cleared 
* Your end duration must be higher than your maximum time frame, so in this example don't set end before 100 ticks or the scenario will stop and will not reach this frame.  

As you notice, there is a duration field for frame 2 and rotation test. 
This rotation expires in 3 seconds.

# Commands

### Start a scenario
`/pnc scenario start <scenarioName>`

### Stop a scenario
`/pnc scenario stop`

If you are not inside a nightclub, or you want to execute this command via console,  
Please use: `/pnc scenario [nightclubName] start <scenarioName>`

# Additional Informations

You want to create an infinite scenario ?   
Just add the loop field to true:

```

{
  "loop": true,
  "end": 200,
  "frames": [
    {
      "time": 0,
      "projectorActions": [
        {
          "projectors":"0,1,2",
          "rotation": {
            "duration": 10,
            "name":"upAndDown"
          }
        }
      ]
    }
  ]...
```

You want the scenario to start automatically when the server is starting ?  
Just name your scenario `default.yml`
