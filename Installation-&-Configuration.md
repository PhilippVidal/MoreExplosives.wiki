# Installation 
1. Subscribe to the More Explosives mod on the steam workshop. 
2. Copy the folder @MoreExplosives from the downloaded files into the root folder of your DayZ server. 
3. Copy the bikey from the key folder into the key folder of your server.
4. Load the mod on your server. How this is done depends on how you are hosting your server, if you are using a .bat file or similar you can add _@MoreExplosives_ to the mod list (_-mod:..._)

# Configuration
This mod does not use a json file, the entire configuration process happens inside a config.cpp file. 
This means that configuration requires a custom server mod that includes the adjusted config values, but it enables inheritance of settings and is less prone to errors. An explanation of how to configure the config file can be found under [How to configure](https://github.com/PhilippVidal/MoreExplosives/wiki/Installation-&-Configuration).

# Mod Settings
```cpp
class CfgMoreExplosives 
{
	//Can base building objects only be raided with MOE explosives? 
	raidOnlyWithMOE = 0;

	//Is raiding only possible during the set timeslots? 
	raidSchedulingEnabled = 0;

	//Can only object with door-like construction parts be raided? (i.e., any built construction part has 'is_gate = 1' set)
	doorRaidOnlyEnabled = 0;

	//Should locks be deleted after an object has successfully been raided? 
	//Without this enabled vanilla dayz locks will usually drop to the ground when the object/part gets destroyed
	deleteLocks = 0;

	//Should the base be destroyed after an object has successfully been raided? 
	//Some parts on base building objects are marked as being a "base" for the object (e.g., the two wooden logs on each side of vanilla dayz fences)
	//Those parts are generally unaffected by damage, but enabling this option will delete them automatically once all other parts are destroyed
	destroyBaseAfterDestruction = 0;

	//Should explosives be attached to whatever target (if any) they are placed on?
	//For example explosives that are placed on the gate of a fence will move with the gate when it is opened
        //Currently does not work with BBP
	parentExplosivesToTarget = 1;


	//0 = No Area Damage will be dealt to base building objects (also turn on damagePlacementTargetDirectly for this!)
	//1 = Any base building object hit by a vanilla dayz explosion will be hit
	//2 = Any base building object that is within the set radius will be hit (manual sphere check)
	areaDamageMode = 1;

	//Which damage system should be used to damage base building objects? 
	//0 = DayZ	(Vanilla)
	//1 = MOE	(Modified)
	selectedDamageSystem = 1;

	//Which base building objects should be cached on 
	//server start-up instead of during the server session?
	//Useful for objects that have many different damage zones and 
	//therefore a lot of data to cache, which could lead to performance issues 
	//when loaded during the actual server session  
	baseBuildingEntitiesToPreload[] = {
		"Watchtower"
	};

	//Only relevant if raid scheduling is enabled 
	class RaidScheduling
	{
		//Offset in hours from UTC (Coordinated Universal Time)
		//Does not automatically account for summer/winter/daylight savings time!
		//e.g. UTC Time = 5pm, Local Time = 7pm => offset = 2
		timeZoneOffset = 1;
		
		//Override this if you want to easily apply the same time slots to each day 
		class Weekday
		{
			timeSlots[] = {};
		};

		class Monday : Weekday
		{
			//Example: 	raiding possible from 1:30 am till 9:49 am 
			//			and from noon till 6 pm
			//timeSlots[] = {
			//	1.5, 9.81667,    //1:30 am till 9:49 am
			//	12.0, 18.0	     //noon till 6 pm
			//};
		};

		class Tuesday : Weekday {};

		class Wednesday : Weekday {};

		class Thursday : Weekday {};

		class Friday : Weekday {};

		class Saturday : Weekday {};

		class Sunday : Weekday {};
	};
};
```

## Raid Scheduling
By default, all times are listed as `UTC`, adjustments to a particular timezone can be made by editing `timeZoneOffset` (this does not automatically adjust for summer/winter/daylight savings time). Time slots can be defined through the `timeSlots` array. Each time slot is made up of a pair of float-values which represent the time on a 24-hour clock. 

Keep in mind that the minute values of these time slots are not in the range of `[0 .. 60]` but `[0 .. 1]`, so for example 3:47 pm (15:47) translates to `15.7834`. To add a timeslot, override the particular subclass for the weekday with your time slot values. Should you want to have the same time slots on each day, you can also override the `Weekday` subclass instead, the time slots will be inherited accordingly.

# Item Settings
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
	ruinAttachmentsOnRuinedChance = 1.0;

	//Does the explosive have to be mounted to be able to explode? (0 or 1)
	hasToBeMounted = 0;
	//Can the explosive take damage while mounted or armed?
	canTakeDamageWhileMounted = 0;
	canTakeDamageWhileArmed = 0;
	//Can this explosive only be used to raid doors? (based on whether an object has a construction part with is_gate = 1)
	canOnlyRaidDoors = 0;

	//Can this explosive only damage the target is was placed on, no other base building object?
	canOnlyDamagePlacementTarget = 0;
	//Can this explosive only be mounted during a raid schedule slot?
	canOnlyMountDuringSchedule = 0;

	//On which targets can the explosive be mounted? 
	//0 = Everywhere
	//1 = Only on Base Building objects
	//2 = Only on selected objects (marked in config)
	mountingMode = 2;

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
                //The final damage dealt to a base building object's damage zone 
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

	//Which explosive types can be mounted on this object? (0 or 1)
	//if not defined defaults to 0 (false)
	//requires "selected only" mounting mode to be set on explosive
	//class MountableExplosives
	//{
	//	MOE_Explosive_Homemade = 1;
	//	MOE_Explosive_Military = 1;
	//};
			
	//Which parts can the explosive be mounted on? (0 or 1)
        //Having a sub-class for a specific explosive type defined enables this feature (hence why it's commented-out by default)
        //Does not work when mounting mode is set to "Everywhere"
        //Part names can be found under "CfgVehicles <OBJECT_TYPE> Construction <MAIN_PART_NAME> <PART_NAME>"
	//Currently this does not work with BBP
	//class MountableParts
	//{
	//	class MOE_Explosive_Homemade
	//	{
	//		wall_metal_up = 1;
	//	};
	//};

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

The configuration requires that you know how to pack a .pbo file (this will not be explained in detail here, but there are plenty of tutorials that can be easily found through a quick google search).
Here's a quick step-by-step guide on how to setup your custom config file.

## Step 1 Create a config.cpp file 
This can be done by creating a new text file and renaming it to `config.cpp`.

## Step 2 Setting up CfgPatches
Setup your `CfgPatches` class inside the `config.cpp` file (see codeblock below).
In this specific case it's mainly used for ensuring that your custom config gets loaded after the original mod and its settings.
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
```
## Step 3 Adjust settings inside config
Add whatever settings you want to adjust to your new `config.cpp` file. 
For example, if you want the to automatically delete locks after they have been removed from a raided base building object, you would add the following code beneath the `CfgPatches` class: 
```cpp 
class CfgMoreExplosives 
{
	//Should locks be deleted after an object has successfully been raided?
	deleteLocks = 1;
};
``` 
Note that in the majority of cases you only have to add the entries for aspects of the mod you are changing, since the rest of the settings gets inherited/copied from the original setup (i.e., the default settings that are set in the mod). 

For the items and different ammo types of the mod you can do it similarly. Lets say you want to make the following changes to the homemade explosive: 
* It should take 40 seconds to mount the explosive
* The explosive should only be able to be detonated when mounted
* To defuse the explosive, pliers are required

```cpp
class CfgVehicles
{
	class MOE_ExplosiveBase;
	class MOE_Explosive_Homemade : MOE_ExplosiveBase
	{
		class MOE_Settings
		{		
			timeToMount = 40;
			hasToBeMounted = 1;

			defuseTools[] = {
			        "Pliers"
			};	
		};
        };
};
```
Note that instead of completely replacing arrays in the config (e.g., armTools, disarmTools & defuseTools) you can also add to/remove from them by using `+=` and `-=` instead when defining them.


## Step 4 Pack custom config into a PBO
Pack the `config.cpp` you created into a PBO, sign it with your bikey and load it like any other mod.

This can be done with Addon Builder (DayZ Tools) or Mikero's Tools. The following shows the basics of this process using DayZ Tool's Addon Builder. 

### Step 4.1 Download and setup DayZ Tools through Steam
### Step 4.2 Create folders for packing
Create 2 folders, one that simply contains the `config.cpp` file you created and a second one (usually prepended by an `@`) that contains a folder called `Addons`. The first folder is the source for packing, the second one that contains the Addon folder is the packing destination. 

![Screenshot_4](https://user-images.githubusercontent.com/56507722/214673586-abe887c8-7f40-4caf-870b-38d6fdecad0c.png)
### Step 4.3 Setup Addon Builder
Open Addon Builder and set the paths accordingly

![Screenshot_1](https://user-images.githubusercontent.com/56507722/214674518-e58213a0-c3f0-478d-aa90-1222b656f483.png)
![Screenshot_3](https://user-images.githubusercontent.com/56507722/214674563-0851e473-1706-4d48-a339-1c5856fafabb.png)
### Step 4.4 Signing the PBO
In the options of Addon Builder you can set your private bikey (this can be created using DayZ Tool's DS Utils, make sure you never share your private key, only use it for signing your PBOs!)

![Screenshot_2](https://user-images.githubusercontent.com/56507722/214675055-d3775e8b-23aa-4945-9325-9a44d402962d.png)

Alternatively, you can manually sign the PBO file after it has been packed.
### Step 4.5 Pack the PBO
Your custom config should now be packed into its own PBO/mod (assuming there are no errors in the config file). This file can be loaded like a normal mod. To upload it to the Steam Workshop you can use DayZ Tool's Publisher.  
![Screenshot_5](https://user-images.githubusercontent.com/56507722/214675892-9b04e2a2-4e01-44f7-8b1d-45de33000a7f.png)



