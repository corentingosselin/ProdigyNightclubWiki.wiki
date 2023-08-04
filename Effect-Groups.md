This is a file example of projectors group `groups.yml`:

```
# Create your own group of effects

# Example:

ACTION_POINTS:
  scene: 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55,56,57,58,59,60,61,62,63,64,65,66,67,68
  left_right_scene: 72,71


# ect
```

# Informations

### What are actionpoints ?  
 
ActionPoint is the new system to display any effect,   
Now you can play any effect on the same point, it makes the process easier to setup and play effects.    


- Groups are useful to start/stop multiple effects with a simple name  
So you can start effects like this: `/pnc actionpoint group start <groupName>`   

You can create some action point group, for example if you have many actionpoint to place to display line of smoke effect, you can use /pnc actionpoint record.   

then left_click on each block you need the new action point, save this with: pnc actionpoint record save <groupName>.   

your group is ready, you can start this with: / pnc actionpoint group start <groupName> <effectOption>.  

### Action group using editor mode.  

Go in edition mode: /pnc edit start.  
Select the actionpoints you need.  
/pnc actionpoint group create <groupName>.  

Remove group:
/pnc actionpoint group remove <groupName>

Stop group or individual:
/pnc actionpoint group stop <groupName>
/pnc actionpoint stop <id>



