This is a file example of projectors group `groups.yml`:

```
# Create your own group of effects

# Example:

effects:
  test:
    particle: '0'
    cube: '0'
  smoke_scene:
    particle: 36,37,38,64,35,34,33,32,31

# ect
```

# Informations

- Groups are useful to start/stop multiple effects with a simple name  
So you can start effects like this: `/pnc effect group start <groupName>`  
Or toggle particle effect grouped with custom params on the fly: `/pnc effect group particle toggle <groupName> <particleType>`  
<particleType> is a custom particle configured in particles.yml file

- Effect id must be present inside the nightclub  

- Please avoid using same id in different groups

# Commands

### Don't want to configure boring file ?  

You can use commands:  
* `/pnc effect group create <groupName> <ids>`  
example: `pnc effect group create test 0,1,2`
play the group effect: `pnc effect group start test`

If your group is composed with particle effect type you can change on the fly:
`/pnc effect group particle toggle test smoke`  
`smoke`is a custom particle defined here (inside particles.yml file):   
![image](https://user-images.githubusercontent.com/8132994/222520592-dec96f5a-3e14-4b8f-adac-31f827c8f0e1.png)



You can also use the editor mode:

if your effects are in place:
* `/pnc edit start <effectType>` 
Then select all effect with right click you need as a group.
* `/pnc group projector create <groupName>` 
* `/pnc edit save` 
 
### You don't like the group ? No problem remove it:
`/pnc effect group remove <groupName>`

