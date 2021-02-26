## Tpa Home and Map
### Description
File Name: `LLtpa.dll`  
LanguagePack: `landpack/tpa.json`  
Config File: `config/tpa.json`  
Database: `data/tpa`

### Functions
tpa: allow player teleport to another player  
home: allow players set up own home  
warp: allow OP set up global teleport point  

### Commands
`/tpa <to/here> <player>` send a teleport request to target player, parameter `to` means teleport to a player's position, parameter `here` means teleport player to your position  
`/tpa gui` open GUI  
`/tpa ac/de/cancel/toggle`  
`ac` accept the request  
`de` refuse the request  
`cancel` cancel the request  
`toggle` change your tpa permission to stop player sending a teleport request to you

`/back` back to deathpoint  
`/suicide` suicide

`/warp go/add/ls/del/gui`
`/warp go <name>` teleport to global teleport point  
`/warp ls` list all the teleport point  
`/warp add <name>` add a teleport point(only OP)  
`/warp del <name>` delete a teleport point(only OP)

`/home go/add/ls/del/gui`
`/home go <name>` teleport to a home  
`/home ls` list your home   
`/home add <name>` add a home  
`/home del <name>` remove a home

<u>OP can use `/homeas` to manage player's home</u>  
example:`/homeas steve ls`  
`/homeas steve del jia`

### Config File
```
{
"max_homes":5, //max home
"tpa_timeout":20000, //request timeouts(millisecond), 20 seconds by default
"tpa_ratelimit":5000, //Cooling time(millisecond)，5 seconds by default
"home_land_distance":8, //stop player set up home point near other players's land
"BACK_ENABLED":true, //enable /back
"SUICIDE_ENABLED":true //enable /suicide
}
```