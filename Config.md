## `BounceForce:`
_Type: Double_  
How high you will bounce, just experiment with it :)
***
## `BounceSound:`
_Type: String_  
The sound that will be played when you bounce.  
Example: BLOCK_SLIME_HIT
***
## `StopWhenCrouch:`
_Type: Boolean_  
When true you will not get bounced when you crouch.
***
## `FallDamage: `
_Type: String_  
If you take falldamage.  
Use 'DISABLED', 'ENABLED' or 'REDUCED'.
## `DeathMessage: `
_Type: String_  
The death message. (Color codes supported)  
When set to '' the default Minecraft deathmessage will be used.
***
## `RequirePermission:`
_Type: Boolean_  
Whether you need the permission `CB.bounce`
***
## `Bounceblocks:`
_Type: Sting List_  
The blocks where you can bounce on.  
Legacy use 'WOOL:1' || 1.13+ use 'ORANGE_WOOL'.
## `IsBlockBlacklist:`
_Type: Boolean_  
If the blocklist above is a blacklist. When true you can bounce on every block exept the ones above.
***
## `Regions:`
_Type: String List_  
The names of the WorldGuard regions.  
Only works when WorldGuard is installed.  
Use 'GLOBAL' to make it work everywhere, make sure when you use 'GLOBAL' to not specify other regions.
## `IsRegionBlacklist:`
_Type: Boolean_  
If the regionlist above is a blacklist.  
When true you can bounce in every region exept the ones above.  
'GLOBAL' will disable the bouncing.  