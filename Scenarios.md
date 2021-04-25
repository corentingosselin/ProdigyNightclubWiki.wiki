Here is the most important part of prodigynightclub !  

This is a scenario example automatically generated `example_scenario.json`

```
{
  "end": 20,
  "frames": [
    {
      "time": 0,
      "rotations": [
        {
          "name": "upAndDown",
          "projectors": "1,2,3,4"
        },
        {
          "name": "upAndDown",
          "group": "test"
        }
      ]
    },
    {
      "time": 10,
      "rotations": [
        {
          "name": "leftAndRight",
          "projectors": "0,5,7,9"
        },
        {
          "name": "leftAndRight",
          "group": "test2"
        }
      ]
    }
  ]
}
```

You can create unlimited scenario inside `prodigynightclub/nightclubs/your_nightclub/scenario`  
A scenario is a simple file able to start animations by a timeline.  
So you can ***schedule*** a concert in advance without executing any command !  
Right now you can only apply projector rotations, but in future updates you will get many more  

In this example scenario:  
* We have 2 frames  
* The first frame start at 0 tick and start 2 rotations  
* The second frame start at 10 ticks and start 2 rotations  
* The scenario duration is 1 second (20 ticks)  

# Commands

### Start a scenario
`/pnc scenario start [scenarioName]`

### Stop a scenario
`/pnc scenario stop`

If you are not inside a nightclub, or you want to execute this command via console,  
Please use: `/pnc scenario [nightclubName] start [scenarioName]`


