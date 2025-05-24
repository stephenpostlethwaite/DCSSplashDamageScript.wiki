I've adapted titi69's Napalm script https://www.digitalcombatsimulator.com/en/files/3340469/ , credit to him and the Olympus mod team for the Napalm method.  (And to Sniex for suggesting Napalm)
    
When napalm (or a weapon designated as napalm) hits the ground it will spawn and destroy several fuel tank structures along the path of the bomb.  Applying flares, unit damage and flames for per each fuel tank.  Please review the settings below:
    
**Enabling**

Napalm effects are enabled for the mk77 by default.  There is an option for napalm override (napalmoverride_enabled)- where it will apply napalm effects to any weapon that you have added into the napalm_override_weapons option.  You can look up the weapons for this in the expl table in the script.
    
    ["napalm_mk77_enabled"] = true, --Enable napalm effects for MK77mod0-WPN and MK77mod1-WPN
    ["napalmoverride_enabled"] = false, --If true, enables napalm effects for weapons in napalm_override_weapons
    ["napalm_override_weapons"] = "Mk_82,SAMP125LD", --Comma-separated list of weapons to override as napalm when overrides enabled, i.e Mk_82,SAMP125LD.  Do not pick CBUs.
    
**Spread and spacing**
    
You can select the number of napalm explosions per bomb and the spacing between each one.  With the default settings there will be 4 big fireballs/fires and those will be 25 meters apart.  The number of those can be reduced in the options and the spacing of them away from eachother - space them too close and the fires may overlap too much.
    
    ["napalm_spread_points"] = 4, --Number of points of explosion per each bomb (aka spawns of dummy fuel tank), so 1 bomb can have 4 fireballs as such
    ["napalm_spread_spacing"] = 25, --Distance m between the points
    
**Phosphor and Flame Effects**
    
Phosphor effects shoot out a number signal flares per each explosion, the multiplier lets you change how many but keeps a little randomisation.  Flame effects add big fires and smoke.
    
    ["napalm_phosphor_enabled"] = true, --If true, enables phosphor flare effects for napalm weapons
    ["napalm_phosphor_multiplier"] = 0.5, --Multiplier for number of phosphor flares that shoot out, there is a level of randomisation in the code already
    
    ["napalm_addflame"] = true, --Enable flame effects at napalm spawn points
    ["napalm_addflame_size"] = 3, --Flame size (1-8, 4 = huge smoke and  fire)
    ["napalm_addflame_duration"] = 180, --Flame duration in seconds napalm_destroy_delay
    
**Delays**
    
You can select how long the script takes to explode and destory/remove the fuel tanks after spawning them, as well as a delay for flames.  The original script had this set to 0.12 which meant you could see the fueltank on the ground from the right angle and distance.  With these settings, the fuel tanks will be hard to catch.
    
    ["napalm_flame_delay"] = 0.01, --Delay in seconds before flame effect
    ["napalm_explode_delay"] = 0.01, --Delay in seconds before putting an exlode on the ground to blow up the spawned fuel tank, original script had this as 0.1
    ["napalm_destroy_delay"] = 0.02, --Delay in seconds before it destroys the fuel tank object, original script had this as 0.12
    
**Napalm Double Width**
    
I'm not really sure how wide these fireballs should be, you have an option to really overdo it with 2 parallel fuel tank spawns, not tested too heavily and not enabled by default
    
    ["napalm_doublewide_enabled"] = false, --Toggle for double-wide napalm (two points per spread point)
    ["napalm_doublewide_spread"] = 15, --Meters either side of bomb vector either side to spawn a fuel tank
    
**Napalm Unit Damage**
    
Having this enabled will spawn a small explosion like with the script's normal blastwave cascade feature.  The distance is calculated from the center of the fuel tank spawn.
    
    ["napalm_unitdamage_enable"] = true, --Enable/disable napalm unit damage
    ["napalm_unitdamage_scandistance"] = 60, --Scan radius in meters
    ["napalm_unitdamage_startdelay"] = 0.1, --Seconds between Napalm exploding and explosion occurring (can be 0 for no delay)
    ["napalm_unitdamage_spreaddelay"] = 0, --If startdelay is greater than 0, explosions are ordered by distance with this gap between each unit
    
The script has a unit category table for the max distance to trigger a damage explosion of the size set in the table per unit category:
    
    napalm_unitcat_tabl = {
    ["Infantry"] = { maxDamageDistance = 50, explosionPower = 0.5 }, 
    ["Tank"] = { maxDamageDistance = 30, explosionPower = 5 }, 
    ["Artillery"] = { maxDamageDistance = 40, explosionPower = 5 }, 
    ["Armored Vehicle"] = { maxDamageDistance = 35, explosionPower = 5 }, 
    ["Anti-Air"] = { maxDamageDistance = 35, explosionPower = 5 }, 
    ["Helicopter"] = { maxDamageDistance = 45, explosionPower = 5 }, 
    ["Airplane"] = { maxDamageDistance = 40, explosionPower = 5 },
    ["Structure"] = { maxDamageDistance = 60, explosionPower = 30 }
}