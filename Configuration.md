This mod does not use a json file, the entire configuration process happens inside a config.cpp file. 
This means that configuration requires a custom server mod that includes the adjusted config values, but it enables inheritance of settings and is less prone to errors. An explaination on how to add a custom config file can be found in [How to configure](https://github.com/PhilippVidal/MoreExplosives/wiki/Configuration#how-to-configure).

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
# How to configure