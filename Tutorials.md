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
