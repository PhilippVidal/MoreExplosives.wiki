This mod does not use a json file, the entire configuration process happens inside a config.cpp file. 
This means that configuration requires a custom server mod that includes the adjusted config values, but it enables inheritance of settings and is less prone to errors. An explanation of how to configure the config file can be found under [How to configure](https://github.com/PhilippVidal/MoreExplosives/wiki/Configuration#how-to-configure).

# Mod Settings
```cpp
class CfgMoreExplosives 
{
	//Can only object with door-like construction parts be raided? (i.e., any built construction part has 'is_gate = 1' set)
	doorRaidOnlyEnabled = 0;

	//Is custom damage for base building object enabled? 
	//If set to 0 explosives will act like vanilla dayz explosives
	customDamageEnabled = 1;

	//Can base building objects only be raided with MOE explosives? 
	raidOnlyWithMOE = 0;

	//Should locks be deleted after an object has successfully been raided?
	deleteLocks = 0;

	//Should the base be destroyed after an object has been successfully been raided? 
	destroyBaseAfterDestruction = 0;

	//Which base building objects should be cached on 
	//server start-up instead of during server session?
	//Useful for objects that have many different damage zones and 
	//therefore a lot of data to cache, which could lead to performance issues 
	//when loaded during the actual server session  
	baseBuildingEntitiesToPreload[] = {
		"Watchtower"
	};
};
```
# Item Parameters 
The majority of settings that can be configured for each item of the mod are encapsuled in a class called `MOE_Settings`.
The code snippets for the different types of items are supposed to be placed inside the the item class definition inside the config.cpp file. 
## Explosives
```cpp
//What ammo to use for the explosion -> Determines Range, vanilla damage and custom base damage (as well as explosion sound & particle played)
ammoType = "MOE_Ammo_ExplosionHomemade";

class MOE_Settings
{		
	//Times to manipulate the explosive in various ways (in seconds)
	timeToArm = 15;
	timetoDisarm = 15;
	timeToDefuse = 20;
	timeToMount = 20;
	timeToDismount = 20;

	//How likely is the explosive to explode when it becomes ruined? (0 - 1)
	explodeOnRuinedChance = 0.0;
	
	//How likely are the attachments to become ruined when the explosive becomes ruined? (0 - 1)
	//Is only relevant for when the explosive is getting ruined by something other than it exploding, 
	//as exploding also deletes the explosive afterwards 
	ruinAttachmentsOnRuinedChance = 1.0;

	//Does the explosive have to be mounted to be able to explode? (0 or 1)
	hasToBeMounted = 0;
	
	//Can the explosive take damage while mounted?
	canTakeDamageWhileMounted = 0;
	
	//Can the explosive take damage while armed? 
	canTakeDamageWhileArmed = 0;
	
	//Can the explosive only deal damage to objects that have a door-like part?
	canOnlyRaidDoors = 0;
	
	//Which explosion behaviour does this explosive use?
	//Explosion Behaviours determine how the explosive detonates
	//For example "MOE_SingleExplosion" just spawns a single explosion at the location of the explosive 
	//Custom behaviours have to be scripted 
	explosionBehaviour = "MOE_SingleExplosion";

	//What triggers can be used with this explosive? 
	attachableTriggers[] = {
		"MOE_Timer_Homemade",
		"MOE_Receiver_Homemade"
	};		

	//Which tools can be used to manipulate (Arm, Disarm, Defuse) the explosive? 
	//Use "Unarmed" for manipulation without any tools, otherwise add classnames
	armTools[] = {
		"Unarmed"
	};
	disarmTools[] = {
		"Unarmed"
	};
	defuseTools[] = {
		"Unarmed"
	};	
};

```

## Detonators
Detonators are a signal source for receivers. 
```cpp
class MOE_Settings 
{		
	//How many receivers can be connected to this source at once? 
	maxConnectedReceivers = 3;

	//What is the maximum range at which a receiver can be triggered (in meters)? 
	maxRange = 100;

	//Which types of receivers can be connected to this source?
	connectableReceivers[] = {
		"MOE_Receiver_Homemade"
	};

	//How likely is this source to fail when triggering a signal? (0 - 1)
	failureChance = 0;

	//How likely is this source to trigger a signal when it becomes ruined? (0 - 1)
	triggerOnRuinedChance = 0;

	//Which modes are available on this detonator? (MOE_EDetonatorModes)
	//0 = SAFE
	//1 = ALL
	//2 = SINGLE
	detonatorModes[] = {
		0, 1, 2
	};
};
```

## Triggers
All triggers have settings for a light that shows up when the trigger is armed. 
For receivers this is a single rgb color, timers can have multiple colors (to visualize the current progress of the countdown).
### Receivers
```cpp
class MOE_Settings
{
	//How many sources can be connected?
	maxConnectedSignalSources = 3;

	//Can a source be connected when the parent explosive is already armed? (0 or 1)
	canBeConnectedToWhenExplosiveArmed = 1;

	class Light
	{
                //Color to show while explosive is armed. 
		colors[] = {
			0, 1, 0
		};

		radius = 1;
		brightness = 1;
	};
};
```
### Timers
```cpp
class MOE_Settings
{
	//Min & max time that can be set on the timer (in seconds)
        //If minTimer == maxTimer -> disables opening the configuration UI
	minTimer = 15;
	maxTimer = 300;

	//Tick interval at the beginning of the timer (in seconds)
	initialTickrate = 2;

	//How much faster the tickrate becomes on each stage change
	//Example: 
	//	Initial Tickrate = 2 => ticks every 2 seconds
	//      On first stage change => ticks every 1 second
	// 	On seconds stage change => ticks every 0.5 seconds
	tickSpeedIncreaseFactor = 2;

	//Stages for the timer (when tickrate increases, i.e., beeps faster, light blinks faster & changes color)
	//Progress of the timer from 0 to 1
	// Stage 0: 0.0 - 0.5
	// Stage 1: 0.5 - 0.8
	// Stage 2: 0.8 - 1.0
	timerStages[] = {
		0.5,							
		0.8	
	};

	//Sound to use for the beeping effect
	beepingSoundset = "MOE_SoundSet_Beeping";

	class Light
	{
		//Light colors for each timer stage 
		// Stage 0: Green
		// Stage 1: Yellow
		// Stage 2: Red
		colors[] = {
			0, 1, 0,
			1, 1, 0,
			1, 0, 0
		};

		radius = 3;
		brightness = 2;
	};

	//NoiseParams for A.I. when beeping occurs
	class Noise
	{			
		strength=200;
		type="sound";	
	};			
};
```
# Ammo Settings 
The settings for ammo types are best explained on a specific example. 
The following code snippet shows the class definition for the homemade explosive ammo. 
```cpp
class MOE_Ammo_ExplosionHomemade : MOE_Ammo_ExplosionBase
{	
        //Max damage range of the explosive in meters  
	indirectHitRange = 5;

        //which particle to play
	particle = "explosion_landmine_01";

        //What sound to use for the explosion
        soundSetExplosion[] = {
		"Landmine_Explosion_SoundSet",
		"Landmine_Explosion_Tail_SoundSet"
	};

        //Vanilla DayZ damage system
	class DamageApplied
	{
		type="FragGrenade";
		class Health
		{
			damage = 150;
		};
		class Blood
		{
			damage = 0;
		};
		class Shock
		{
			damage = 50;
		};
	};

        //Custom MOE Settings
	class MOE_Settings 
	{
                //Custom base building damage 
                //The final damage dealt to an base building object's damage zone 
                //is calculated the following way for each explosive type:
                //Final damage = ammo damage * object multiplier * damage zone multiplier * distance multiplier
		damage = 1000;

                //In which range will the max damage be dealt? 
                //Between this range and the max range the damage will fall off linearly
		fullDamageRange = 2;

                //Orientation offset for the particle
                //Most particle face upwards, custom ones might not though
		particleOrientation = "0 -90 0";
	};
};
```

# Base Building Object Settings
Similar to the items of the mod, base building objects also make use of the `MOE_Settings` subclass to configure them for the custom base damage.
One part of the base building settings is located in the root of the class definition, while the other parts are located in each of the damagezones of the object (See `Fence` and `Watchtower` classes [here](https://github.com/PhilippVidal/MoreExplosives/blob/main/MoreExplosives/Config/config.cpp)).
## Object Settings 
```cpp
class MOE_Settings
{
	//Entity multipliers for each explosive type
	//if not defined defaults to 1
	class DamageMultipliers
	{
		MOE_Explosive_Homemade = 1;
		MOE_Explosive_Military = 1;
	};

	//Manually determined order in which the damage zones are damaged
	//zones that are not listed get appended at the end
        //Damage Zones are defined under `Classname/DamageSystem/DamageZones/` for base building items
        //In this example some of the damage zones for DayZ's Fences are used
	damageZonePriorities[]= 
	{
		"Wall_Metal_Up",
		"Wall_Metal_Down",
		"Wall_Wood_Up",
		"Wall_Wood_Down",
		"Wall_Base_Up",
		"Wall_Base_Down"
	};
};
```
## Damage zone settings 
```cpp 
class MOE_Settings
{
	//Which construction parts (not damage zones!) have to 
	//be destroyed (i.e., not build) for this zone to be damageable
	//i.e., as long as "wall_metal_down" or "wall_wood_down" are build, this zone will not be damaged
	requiredDestroyedParts[]={
		"wall_metal_down",
		"wall_wood_down"
	};

	//Damagezone multipliers for each explosive type
	//if not defined defaults to 1
	class DamageMultipliers
	{
		MOE_Explosive_Homemade = 13;
		MOE_Explosive_Military = 13;
	};
};
```
# How to configure

Configuration of this mod is done through a config.cpp file and is essentially just overriding config values of the existing items and classes.
An example for what this looks like for the default settings of the mod can be found [here](https://github.com/PhilippVidal/MoreExplosives/blob/main/MoreExplosives/Config/config.cpp) and there are example files for reference located [here](https://github.com/PhilippVidal/MoreExplosives/tree/main/Configuration%20Files).

The configuration requires that you know how to pack a .pbo file (this will not be explained here, but there are plenty of tutorials that can be easily found through a quick google search).
The following code can be used as a template to build your custom settings upon: 
```cpp
class CfgPatches
{
    //Change the class name to whatever you like
    class CustomMOEConfig
    {
        units[]={};
        weapons[]={};
        requiredVersion=0.1;

        //This ensures that the adjusted values are loaded after the original default configuration of the mod (and therefore override it)
        //If you are using items from other mods (e.g., BBP), make sure that you add their CfgPatches class to 
        //the required addons to ensure the correct load order
        requiredAddons[] = {
            "MoreExplosives_Config"   
        };
    };
};

/////////////////////////////////////
///// General Mod Configuration /////
/////////////////////////////////////

class CfgMoreExplosives 
{
	//Can only object with door-like construction parts be raided? (i.e., any built construction part has 'is_gate = 1' set)
	doorRaidOnlyEnabled = 0;

	//Is custom damage for base building object enabled? 
	//If set to 0 explosives will act like vanilla dayz explosives
	customDamageEnabled = 1;

	//Can base building objects only be raided with MOE explosives? 
	raidOnlyWithMOE = 0;

	//Should locks be deleted after an object has successfully been raided?
	deleteLocks = 0;

	//Should the base be destroyed after an object has been successfully been raided? 
	destroyBaseAfterDestruction = 0;

	//Which base building objects should be cached on 
	//server start-up instead of during server session?
	//Useful for objects that have many different damage zones and 
	//therefore a lot of data to cache, which could lead to performance issues 
	//when loaded during the actual server session  
	baseBuildingEntitiesToPreload[] = {
		"Watchtower"
	};
};


//////////////////////////////
///// Ammo Configuration /////
//////////////////////////////

class CfgAmmo
{
	class MOE_Ammo_ExplosionBase;
	class MOE_Ammo_ExplosionHomemade : MOE_Ammo_ExplosionBase
	{	
		indirectHitRange = 5;
		particle = "explosion_landmine_01";
		class DamageApplied
		{
			type="FragGrenade";
			class Health
			{
				damage=150;
			};
			class Blood
			{
				damage=0;
			};
			class Shock
			{
				damage=50;
			};
		};

		class MOE_Settings 
		{
			damage = 1000;
			fullDamageRange = 2;
			particleOrientation = "0 -90 0";
		};
	};

	class MOE_Ammo_ExplosionMilitary : MOE_Ammo_ExplosionBase
	{	
		indirectHitRange = 7;
		particle = "explosion_landmine_01";
		class DamageApplied
		{
			type="FragGrenade";
			class Health
			{
				damage=300;
			};
			class Blood
			{
				damage=0;
			};
			class Shock
			{
				damage=100;
			};
		};

		class MOE_Settings 
		{
			damage = 2000;
			fullDamageRange = 2;
			particleOrientation = "0 -90 0";
		};
	};
};


////////////////////////////////
///// Object Configuration /////
////////////////////////////////

class CfgVehicles
{
	///////////////////////
	///// MOE Objects /////
	///////////////////////

	class MOE_ItemBase;
	class MOE_ExplosiveBase;
	class MOE_DetonatorBase;
	class MOE_ComponentReceiverBase;
	class MOE_ComponentTimerBase;
	
	//////////////////////
	///// Explosives /////
	//////////////////////

	class MOE_Explosive_Homemade : MOE_ExplosiveBase
	{
		ammoType = "MOE_Ammo_ExplosionHomemade";

		class MOE_Settings
		{		
			timeToArm = 15;
			timetoDisarm = 15;
			timeToDefuse = 20;
			timeToMount = 20;
			timeToDismount = 20;

			explodeOnRuinedChance = 0.0;
			ruinAttachmentsOnRuinedChance = 1.0;

			hasToBeMounted = 0;
			canTakeDamageWhileMounted = 0;
			canTakeDamageWhileArmed = 0;
			canOnlyRaidDoors = 0;
			
			explosionBehaviour = "MOE_SingleExplosion";

			attachableTriggers[] = {
				"MOE_Timer_Homemade",
				"MOE_Receiver_Homemade"
			};		

			armTools[] = {
				"Unarmed"
			};
			disarmTools[] = {
				"Unarmed"
			};
			defuseTools[] = {
				"Unarmed"
			};	
		};
    };

	class MOE_Explosive_Military : MOE_ExplosiveBase
	{
		ammoType = "MOE_Ammo_ExplosionMilitary";

		class MOE_Settings
		{		
			timeToArm = 15;
			timetoDisarm = 15;
			timeToDefuse = 20;
			timeToMount = 20;
			timeToDismount = 20;

			explodeOnRuinedChance = 0;
			ruinAttachmentsOnRuinedChance = 1.0;

			hasToBeMounted = 0;
			canTakeDamageWhileMounted = 0;
			canTakeDamageWhileArmed = 0;
			canOnlyRaidDoors = 0;

			explosionBehaviour = "MOE_SingleExplosion";

			attachableTriggers[] = {
				"MOE_Timer_Military",
				"MOE_Receiver_Military"
			};

			armTools[] = {
				"Unarmed"
			};

			disarmTools[] = {
				"Unarmed"
			};

			defuseTools[] = {
				"Unarmed"
			};	
		};
    };

	//////////////////////
	///// Detonators /////
	//////////////////////

	class MOE_Detonator_Homemade : MOE_DetonatorBase
	{
		class MOE_Settings
		{		
			maxConnectedReceivers = 2;
			maxRange = 300;
			
			connectableReceivers[] = {
				"MOE_Receiver_Homemade"
			};

			failureChance = 0;
			triggerOnRuinedChance = 1.0;

			detonatorModes[] = {
				0, 1
			};
		};
	};

	class MOE_Detonator_Military : MOE_DetonatorBase
	{
		class MOE_Settings
		{		
			maxConnectedReceivers = 5;
			maxRange = 12000;
			connectableReceivers[] = {
				"MOE_Receiver_Military"
			};

			detonatorModes[] = {
				0, 1, 2
			};
		};
	};


	/////////////////////
	///// Receivers /////
	/////////////////////

	class MOE_Receiver_Homemade: MOE_ComponentReceiverBase
	{
		class MOE_Settings
		{
			maxConnectedSignalSources = 3;
			canBeConnectedToWhenExplosiveArmed = 1;

			class Light 
			{
				colors[] = {
					0, 0, 1
				};

				radius = 1;
				brightness = 3;
			};	
		};
	};

	class MOE_Receiver_Military: MOE_ComponentReceiverBase
	{
		class MOE_Settings
		{
			maxConnectedSignalSources = 5;
			canBeConnectedToWhenExplosiveArmed = 1;

			class Light 
			{
				colors[] = {
					0, 1, 0
				};

				radius = 1;
				brightness = 3;
			};	
		};
	};


	//////////////////
	///// Timers /////
	//////////////////

	class MOE_Timer_Homemade : MOE_ComponentTimerBase
	{
		class MOE_Settings
		{
			minTimer = 30;
			maxTimer = 300;
			initialTickrate = 2;
			tickSpeedIncreaseFactor = 2;
			timerStages[] = {
				0.5,						
				0.75,	
				0.875	
			};

			beepingSoundset = "MOE_SoundSet_Beeping";

			class Light 
			{
				colors[] = {
					0, 1, 0,
					1, 1, 0,
					1, 0, 0
				};

				radius = 2;
				brightness = 3;
			};

			class Noise
			{			
				strength=100;
				type="sound";	
			};			
		};
	};
	
	class MOE_Timer_Military : MOE_ComponentTimerBase
	{
		class MOE_Settings
		{
			minTimer = 30;
			maxTimer = 300;
			initialTickrate = 1.5;
			tickSpeedIncreaseFactor = 2;
			timerStages[] = {
				0.5,						
				0.75,	
				0.875	
			};

			beepingSoundset = "MOE_SoundSet_Beeping";

			class Light 
			{
				colors[] = {
					0, 1, 0,
					1, 1, 0,
					1, 0, 0
				};

				radius = 2;
				brightness = 3;
			};

			class Noise
			{			
				strength=100;
				type="sound";	
			};			
		};
	};



	/////////////////////////////////
	///// Base Building Objects /////
	/////////////////////////////////

	class Inventory_Base;
	class BaseBuildingBase;
	class Fence : BaseBuildingBase
	{
		class MOE_Settings
		{
			//Entity multipliers for each explosive type
			//if not defined defaults to 1
			class DamageMultipliers
			{
				MOE_Explosive_Homemade = 1;
				MOE_Explosive_Military = 1;
			};
		};

		class DamageSystem
		{
			class DamageZones
			{
                                //This is where the inheritance inside the config file comes in handy
                                //Wall_Base_Up inherits from Wall_Base_Down, this means the damage multipliers for the explosive
                                //set here will also apply to Wall_Base_Up
                                //This makes the configuration a lot easier, especially if there are a lot of 
                                //damage zones that have inheritance (see Watchtower)
				class Wall_Base_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 13;
							MOE_Explosive_Military = 13;
						};
					};
				};

				class Wall_Wood_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 8.5;
							MOE_Explosive_Military = 8.5;
						};
					};
				};

				class Wall_Metal_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 6.25;
							MOE_Explosive_Military = 6.25;
						};
					};
				};

				class Wall_Platform
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 19;
							MOE_Explosive_Military = 19;
						};
					};
				};
			};
		};
	};

	class Watchtower : BaseBuildingBase
	{	
		class MOE_Settings
		{
			class DamageMultipliers
			{
				MOE_Explosive_Homemade = 1;
				MOE_Explosive_Military = 1;
			};
		};

		class DamageSystem
		{
			class DamageZones
			{
				class Level_1_Stairs
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 8.5;
							MOE_Explosive_Military = 8.5;
						};
					};
				};

				class Level_1_Wall_1_Base_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 13;
							MOE_Explosive_Military = 13;
						};
					};
				};

				class Level_1_Wall_1_Wood_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 8.5;
							MOE_Explosive_Military = 8.5;
						};
					};
				};

				class Level_1_Wall_1_Metal_Down
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 6.25;
							MOE_Explosive_Military = 6.25;
						};
					};
				};

				class Level_3_Roof
				{
					class MOE_Settings
					{
						class DamageMultipliers
						{
							MOE_Explosive_Homemade = 10;
							MOE_Explosive_Military = 10;
						};
					};
				};
			};
		};
		

	};
};
```





