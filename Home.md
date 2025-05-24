**Splash Damage 3.x Script Information:**

When a weapon is fired the script tracks it, when it no longer exists it performs several actions depending on the options.  Weapons have to be manually added (and most are from the original 2.x days) to a table for them to be tracked.

i.e explTable = {
    --*** WWII BOMBS ***
    ["British_GP_250LB_Bomb_Mk1"] = { explosive = 100, shaped_charge = false },

Actions then include:

**1. Larger explosions**

The script adds on an additional explosion, the size set in the expl table in the script (as mentioned above).  This is the same as the explosion trigger in the mission editor but in this case it places it on the weapons last known location before it stopped existing.

    Toggled with ["larger_explosions"] = true

**2. Wave explosions**

A blastwave area is calculated based off the explosive amount from the largest explosion, which does NOT damage units in the area but instead will review them for damage modelling and cascade explosions.

Cascading explosions - By default, if a unit has 60% health left (configurable), so has been damaged 40%, it will trigger a cascade explosion to the unit.  This is an additional explosion, the power of which is calculated from the initial explosion power and the distance away. There's also extra damage that can be done to a building if it's affected. It is possible to force a cascade for every unit in the blastwave area.  See options below:

    ["cascade_explode_threshold"] = 60,   --only trigger cascade explosion if the unit's current health is <= this percent of its maximum, setting can help blow nearby jeeps but not tanks
    ["always_cascade_explode"] = false, --switch if you want everything to explode like with the original script

Damage model - if a unit is damaged a certain amount it may be rendered unable to fire:

["damage_model"] = true
["unit_disabled_health"] = 30, --if health is below this value after our explosions, disable its movement 
["unit_cant_fire_health"] = 40, --if health is below this value after our explosions, set ROE to HOLD to simulate damage weapon systems
["infantry_cant_fire_health"] = 60,  --if health is below this value after our explosions, set ROE to HOLD to simulate severe injury

**3. Ordnance protection**

When a weapon explodes if there is another weapon close by i.e 10m, it will try to skip the addition larger_explosion from item 1.  If the tracked weapon is destroyed by another one and it's close to the ground it will snap a larger explosion to the ground so that there will still be some effect.  SAM missiles are not tracked so shouldn't affect this.

    ["ordnance_protection"] = true, --Toggle ordinance protection features
    ["ordnance_protection_radius"] = 10, --Distance in meters to protect nearby bombs
    
**4. Cargo cook off, debris explosions, fuel explosions**

When a weapon explodes the script reviews the before and after area for any vehicles that are damaged or no longer exist.  If they are in the cargo table in the script they will cause a cook off (multiple explosions over a set time) and/or causes a large fire for a short time.  There will also be debris explosions if a vehicle cooks off, which are little explosions that will randomly explode in a small area around the vehicle.

Example table entry:

--#Called Ural-4320 in game, but in code its Ural-375
    ["Ural-375"] = {
        cargoExplosion = true,
        cargoExplosionMult = 1,
        cargoExplosionPower = 200,
        cargoCookOff = true,
        cookOffCount = 4,
        cookOffPower = 1,
        cookOffDuration = 20,
        cookOffRandomTiming = true,
        cookOffPowerRandom = 50,
        isTanker = true,
        flameSize = 1,
        flameDuration = 30,
    },

Debris setup:

["debris_effects"] = true --Enables debris explosions
["debris_power"] = 1 --Power of debris explosions
["debris_count_min"] = 6 --Min debris pieces
["debris_count_max"] = 12 --Max debris pieces
["debris_max_distance"] = 10 --Max debris travel distance (m)
    
It's possible to enable this for all vehicles by setting the below to true (and options of what values to default to are in the script)

["smokeandcookoffeffectallvehicles"] = false, --Enable effects for all ground vehicles not in cargoUnits vehicle table
["allunits_enable_smoke"] = false,
["allunits_enable_cookoff"] = false,

**5. Ground ordnance tracking**

Disabled by default, this will track ground ordnance like shells, cannons, naval, missile arty etc.  If enabled it will track these the same way as it does for your aircraft's weapons.  

The requires the shell to be added in the expl table, i.e 
["weapons.shells.M_105mm_HE"] = { explosive = 12, shaped_charge = false, groundordnance = true }, --105mm HE shell, M119/M102 (~10-15 kg TNT equiv)

To enable:
["track_groundunitordnance"] = true --Enables tracking

**6. Cluster bombs**

This is disabled by default as I'm not sure how usable it really is, kind of half baked and abandoned but it tries to imitate cluster spread a bit more.  It will try to calculate the spread of cluster munitions but results vary.

It can be enabled by setting the below to true and also adjusting a number of options for base spread

["cluster_enabled"] = false --Enables cluster effects
["cluster_base_length"] = 150 --Base forward spread (m)

**7.  Giant Explosions**
If you call any unit/structure GiantExplosionTarget[x]  i.e GiantExplosionTargetTank1, configurable on damage or only death, it will cause a giant explosion.  The giant explosion is made up of, by default, 250 explosions of power 6000.  As mentioned in a previous post I'm using this to help simulate a large munition stockpile explosion. It's not ideal to use in a crowded area as the damage blastwave is pretty extensive to be able to get it to show a big explosion.  Explosion power, number of explosions, scale of the whole effect etc is in the options for someone to adjust if they wish.

A couple of relevant settings:
["giant_explosion_power"] = 6000,    --Power in kg of TNT (default 8 tons)
["giant_explosion_count"] = 250,      --Number of explosions (default 250)

Script is tested with the targets not moving and it will note the location of the unit/structure at the start of the mission.  If the unit is going to move during the mission then the below setting needs changing to false:

    ["giant_explosion_target_static"] = false, --Toggle to true for static targets (store position once), false for dynamic (update every second)

**8. Game messages, debugging, missing weapons, radio commands**

Game messages, if you set game message to true then on mission start it will state that you're running the script..

    ["game_messages"] = false, --enable some messages on screen

Setting weapon missing message to true will show if a weapon is not in the script and isn't being tracked

    ["weapon_missing_message"] = false, --false disables messages alerting you to weapons missing from the explTable

If you enable the radio menu, pressing f10 will allow you to change all kinds of settings ingame for your own testing without having to edit the script.  (Changes are no saved).  You can also trigger the giant explosion over and over if needed for testing.

    ["enable_radio_menu"] = false, --enables the in-game radio menu for modifying settings

-

To use the script in your mission, add a Mission Start trigger with the action DO SCRIPT FILE (splash_damage_3.2.lua).

PLEASE NOTE IF YOU'RE MAKING CHANGES TO THE SETTINGS IN THE LUA AFTER YOU'VE ADDED THE TRIGGER:
When you select the file in the trigger, it uploads a copy to the miz file at that point, further changes will not be reflected.  You need to remove and re-add the trigger or select a different file and then back to the script.

-

Feel free to ask questions/report issues/make requests on the forum, DM, discord etc, and I hope you can enjoy the results.