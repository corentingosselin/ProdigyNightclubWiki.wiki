# Getting started

You can enable musics right now !  The musics are real and provided by the way of resourcepack.   
Check your nightclub.yml config file of your nightclub, you can have 1 resourcepack per nightclub:   
Set resourcepack enabled field to true.   
The link is a default direct download link provided by myself with some musics inside.
```
resourcepack:
  enabled: true
  direct_url: https://drive.google.com/uc?export=download&id=1PIZ6lJ1bMwNTW03SbX836ts85fQriwV3&confirm=t
```

Then use /pnc reload

You must set an exit location to use the resourcepack feature.   
Because the player is teleported outside the nightclub in case of download failure
Go where you want the player to be teleported (must be outside the nightclub), then use /pnc nightclub setexit

# Commands

/pnc music play <musicName>    
/pnc music playlist <loop(true/false)>   
If loop is true, the music will start over after reaching the last music to listen.   
/pnc music stop.  

You can play the music via commandblock with:   
/pnc music play <nightclub> <musicName>

# Make your own resourcepack with custom musics

I recently saw a really useful website to make your own resourcepack with custom musics:    
https://spartacus04.github.io/jext-reborn/.  
Then upload your resourcepack zipped on any website you want, I personally host it on dropbox(be careful zip files and not a folder with files inside).  
You must get a direct download link otherwise the plugin would not be able to set the resourcepack to your players.  

You must now report your musics inside music.yml file:   

```
junkiesword: 125
mikeboi: 210
precioustime: 245
burak: 210
xrave: 261
chaozimpact: 113
nirvana: 316
tremel: 236
dunisco: 184
```

Music name must be the same as your resourcepack.   
Also provide the duration of the music in second, this is needed for the playlist feature, so the plugin knows when to switch of music.
