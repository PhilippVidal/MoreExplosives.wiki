# How to calculate the damage to base building objects
Explosives do not use the default damage system to deal damage to objects inherited from the `BaseBuildingBase` class (but they do for anything else!). 
The basic formula for damage done to each damage zone on a base building object is:

`damage dealt = ammo damage * entity multiplier * damage zone multiplier * distance multiplier`.
## Ammo damage
The damage for each ammo type used by the explosives is defined inside the `CfgAmmo` class inside a config file.
The damage values inside the `DamageApplied` subclass are used for vanilla DayZ damage calculations, while the damage value inside the `MOE_Settings` subclass is used as the base damage to base building objects. (By default, Homemade Explosives do 1000 damage, Military Explosives do 2000 damage)
```cpp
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
                                //This is the damage done for all objects that do not inherit from the BaseBuildingBase class 
                                //i.e., the damage for the vanilla DayZ damage system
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
                        //This is the base damage used for base building objects
			damage = 1000;
			fullDamageRange = 2;
			particleOrientation = "0 -90 0";
		};
	};
};
```
## Entity Multiplier
Each base building object can have an entity multiplier per explosive type (i.e., classname), this defaults to `1` if it is not defined 
```cpp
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
};
```
## Damage Zone Multiplier
Each damage zone on a base building object can have its own multiplier as well, just like the Entity Multiplier this also defaults to 1 if not defined 
```cpp
class Fence : BaseBuildingBase
{
	class DamageSystem
	{
		class DamageZones
		{
			class Wall_Base_Down
			{
				class MOE_Settings
				{
					//Damagezone multipliers for each explosive type
					//if not defined defaults to 1
					class DamageMultipliers
					{
						MOE_Explosive_Homemade = 13;
						MOE_Explosive_Military = 13;
					};
				};
			};

                };
	};
};
```
## Distance Multiplier
The distance multiplier is always a value in the range of `[0 .. 1]` and depends on how far the explosion is from the position of the damage zone that is being damaged. The value itself falls of linearly to the edge of the damage radius, if a full damage range is defined, this multiplier will be 1 within this range and then fall of linearly to 0 to the edge of the damage radius.

Assuming the damage zone is within the full damage range (`distance multiplier = 1.0`), the damage to the `Wall_Base_Down` damage zone of a `Fence` when using a explosive that uses `MOE_Ammo_ExplosionHomemade` as its ammo type (i.e., a Homemade Explosive), the following damage calculation takes place (using values from the example code snippets):

`1000` * `1` * `13` * `1` = `13000` max. damage dealt

By default, the `Wall_Base_Down` damage zone of a fence has `12000` health, so a homemade explosive is able to zero this zone (and destroy the associated building part) with a single explosion. Depending on how the damage is configured and what exactly the goal is, it might be a good idea to have the max. damage dealt be slighlty higher than the damage needed to destroy a damage zone, otherwise an explosion might fall just short of destroying a damage zone because it was slighlty too far away. 

## Where to find the health values of damage zones and which construction parts they are associated with
The health values for each damage zone can be found in the config entry of a base building object, for `Fences` and `Watchtowers` this config can be found in `DZ\gear\camping\config.cpp`.

The config path for the health value is:

`CfgVehicles [Classname] DamageSystem DamageZones [Damage Zone Name] Health hitpoints`.


The associated construction part(s) can be found there as well:

`CfgVehicles [Classname] DamageSystem DamageZones [Damage Zone Name] componentNames`

```cpp
class CfgVehicles
{
	class Fence: BaseBuildingBase
	{
		class DamageSystem
		{
			class DamageZones
			{
				class Wall_Base_Down
				{
					class Health
					{
						hitpoints=12000;					
					};		
					
					componentNames[]=
					{
						"wall_base_down"
					};					
				};	
			};
		};
	};
};
```

# How to affect which damage zones can be damaged and in what order 
## Damage Zone Priority
Each base building object can have a string array added to their `MOE_Settings` subclass that changes the order in which the damage zones are damaged.
The remaining damage zones that are not listed in this array will be appended at the end of it automatically. 
For example the following configuration will make it so that `Metal` and `Wood` damage zones (and therefore also their assigned building parts) are handled before the `Base` damage zones of the wall.
```cpp
class Fence : BaseBuildingBase
{
	class MOE_Settings
	{

		//Manually determined order in which the damage zones are damaged
		//zones that are not listed get appended at the end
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
};
``` 
## Required Destroyed Parts 
Each damage zone on a base building object can have a string array of construction parts (not damage zones!) defined that prevent damaging this specific zone. Damaging a damage zone will be skipped if at least one of the parts in this array is currently build.
For example the following configuration prevents damaging the `Wall_Base_Down` damage zone while either the `wall_metal_down` or `wall_wood_down` parts are constructed.
```cpp
class Fence : BaseBuildingBase
{
	class DamageSystem
	{
		class DamageZones
		{
			class Wall_Base_Down
			{
				class MOE_Settings
				{
					//Which construction parts (not damage zones!) have to 
					//be destroyed (i.e., not build) for this zone to be damageable
					//i.e., as long as "wall_metal_down" or "wall_wood_down" are build, this zone will not be damaged
					requiredDestroyedParts[]={
						"wall_metal_down",
						"wall_wood_down"
					};
					
				};
			};
		};
	};
};
```
# How to add new explosives

There are 3 steps to adding a new basic type of explosive:
1. Creating a `config.cpp` file in which you inherit a new class for your custom explosive from `MOE_ExplosiveBase`
2. Creating a new script file that contains a class for your custom explosive that also inherits from `MOE_ExplosiveBase`
3. Packing these 2 files in a PBO file as a new mod that has a dependency on the More Explosives mod 

## 1. Creating the config file 
Create a new text file and rename it to `config.cpp` (or use an existing config.cpp file if you already have one for this mod)
```cpp
//Make sure to require MoreExplosives_Config as an addon, 
//this ensures that your mod is loaded after the original 
class CfgPatches
{
    class YourOwnMod
    {
        units[]={};
        weapons[]={};
        requiredVersion=0.1;
        requiredAddons[] = {
            "MoreExplosives_Config"
        };
    };
};

class CfgVehicles
{
        class MOE_ExplosiveBase;
        class Your_Custom_Explosive_Classname : MOE_ExplosiveBase
	{
		scope = 2; 
		displayName = "My custom explosive";
		descriptionShort="This is a custom explosive I made!";
		model="YourOwnMod\Data\Models\Your_Explosive_Model.p3d";
		weight = 4500;    //Weight of the item in your inventory
		itemSize[]={3,3}; //Inventory size
		
                //You can define memory points in your .p3d file to, for example, define where 
                //on the model the light should appear
		memoryPoints[] = {
			"your_light_memory_point"
		};

                //These are only needed if your explosive model has a trigger or other parts that should 
                //visually change during use (e.g., showing the digits of the remaining time on of the countdown on a screen)
		//hiddenSelections[] = {		
		//	"SomeSelection"
		//};

		//hiddenSelectionsTextures[] = {		
		//	"YourOwnMod\Data\Textures\your_texture_file.paa"
		//};

		//hiddenSelectionsMaterials[] = {
		//	"YourOwnMod\Data\Textures\your_model.rvmat"
		//};
	
                //You can use hide animations and others to hide parts of the explosive model under certain conditions 
                //For example, the model of the circuitboard (homemade timer) exists as a separate model and additionally also
                //as a part of the homemade explosive model, the same goes for the broken radio (homemade receiver)
                //Depending on which trigger type is attached (or if there is none attached at all) and whether the explosive is 
                //armed or not, these parts of the homemade explosive model get hidden/shown
		//class AnimationSources
		//{
		//	class HideSomething
		//	{
		//		source="user";
		//		animPeriod=0.01;
		//		initPhase=1;
		//	};
		//};	

		//There are some other aspects you can set up in here, such as the DamageSystem classes of DayZ or which itemBehaviour 
                //(e.g., one handed or two handed) your custom explosive uses, those will be skipped here but you can take a look at the config file 
                //included in the mod and go from there (https://github.com/PhilippVidal/MoreExplosives/blob/main/MoreExplosives/Data/config.cpp)
        };
};
```

## 2. Creating the script file 
Create a new text file and rename it to `Your_Custom_Explosive_Classname.c`
```cs
class Your_Custom_Explosive_Classname : MOE_ExplosiveBase
{
        //There are several functions you can override to adjust aspects of the base class to your custom explosive 
        //Most of them are only required if you want to do visual changes during use; depending on your model and use-case
        //none of these may be needed at all

        //These two functions can be used to adjust for potential positional and rotational differences in your model (in local/model space)
        //Which direction is "forward" (i.e., the front facing side/side of the model that faces the player when placing)
        //may differ from model to model
        //Similary, the model might not be centered at the origin point in your .p3d file (e.g., to fit the holding animation properly)
	override vector GetPlacementPositionOffset()
	{
		return "0 0 0";
	}
	
	//Yaw, Pitch, Roll in degrees
	override vector GetPlacementRotationOffset()
	{
		return "0 0 0";
	}


        //If you defined a custom location for the light on the explosive inside your .p3d file
        //and the config you add it here as well, the light will be attached to this position on your model
	override string GetLightMemoryPoint()
	{
		return "your_light_memory_point";
	}

        //There are other functions that can be used but these depend heavily on your specific use-case 
        //Feel free to message me on discord if you want to get this working and need any help
        //Here are a few that are used in the Homemade Explosive and Military Explosive, mainly for the visual updating

        //Used for changing the textures on the client when a change occurs on the trigger (e.g., a second passed on the timer)
        //void UpdateTimerVisuals(notnull MOE_ComponentTimerBase timer, int timerValueOverride = -1)
        //void UpdateReceiverVisuals(notnull MOE_ComponentReceiverBase receiver)

        //Mainly used to hide/unhide parts of the model (e.g., when a trigger gets attached or when the explosive gets armed/disarmed)
        //void UpdateAttachmentVisuals()
}
```
