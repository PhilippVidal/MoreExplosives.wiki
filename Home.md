# Mod Info
[More Explosives](https://steamcommunity.com/sharedfiles/filedetails/?id=2916864737) is a mod for DayZ that adds several new types of explosives. 
These explosives can be remote detonated or triggered through the use of a timer. 
In addition to this, the mod offers a similar raiding experience to the [Breachingcharge mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1827241477).

Explosives have to be combined with a triggering device (e.g., a timer or receiver) to be useful.
Once an appropriate trigger has been attached, the explosive can be armed (i.e., connected to the attached trigger), this locks the trigger to the explosive and enables the explosive to detonate.  
Additionally, an armed explosive can also be mounted on a surface to lock it into place, requiring a player to dismount it in order to pick it up again. 

When using a timer as a trigger, the player can adjust the countdown between a min. and max. value and start the timer. 
If the min. timer equals the max. timer the player can't configure the countdown (i.e., similar behaviour to the Breachingcharge mod).

When using a receiver as the trigger, the player has to connect the receiver to a detonator. 
Detonators can be connected to multiple receivers and have several different modes that allow the player to select a single explosive, detonate all connected explosives at once, or make the detonator safe to prevent accidents (default keybind for this is `X`, but this can be changed in the control settings). 

The explosives make use of DayZ's damage system to damage most items in the game, but apply damage differently to base building objects in order to allow for greater configuration when it comes to base raiding. 

Several aspects of these items can be [configured](https://github.com/PhilippVidal/MoreExplosives/wiki/Installation-&-Configuration) to fit a server and their intended usage.


# Classnames

| Item | Classname |
| --- | --- | 
| Homemade Explosive | MOE_Explosive_Homemade |
| Military C4 | MOE_Explosive_Military |
| Homemade Detonator | MOE_Detonator_Homemade |
| Military Detonator | MOE_Detonator_Military |
| Homemade Receiver | MOE_Receiver_Homemade | 
| Military Receiver | MOE_Receiver_Military | 
| Homemade Timer | MOE_Timer_Homemade | 
| Military Timer | MOE_Timer_Military | 
| Stick of C4 | MOE_C4_Stick | 
| Bottle of Gunpowder | MOE_Gunpowder | 
| Bottle of Sulfurpowder | MOE_Sulfurpowder | 
| Bottle of Charcoalpowder | MOE_Charcoalpowder | 

# Crafting Recipes

| Item | Recipe |
| --- | --- | 
| Homemade Explosive | 1x Full Bottle of Gunpowder (Quantity: 1000) + 1x Burlap Sack |
| Military C4 | 2x Stick of C4 |
| Bottle of Gunpowder (Quantity Result: 100) | Charcoalpowder (Quantity Cost: 100) + Sulfurpowder (Quantity Cost: 100) |

# Types Template 
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<types>
	<type name="MOE_Explosive_Homemade">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Explosive_Military">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Detonator_Homemade">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Detonator_Military">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Receiver_Homemade">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Receiver_Military">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Timer_Homemade">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Timer_Military">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_C4_Stick">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Gunpowder">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Sulfurpowder">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
	<type name="MOE_Charcoalpowder">
		<nominal></nominal>
		<lifetime></lifetime>
		<restock></restock>
		<min></min>
		<quantmin></quantmin>
		<quantmax></quantmax>
		<cost></cost>
		<flags count_in_cargo="1" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name=""/>
		<usage name=""/>
		<value name=""/>
	</type>
</types>
```

# Planned Content
* New types of explosives 
* New types of explosion behaviors
* Raid Notifications 
* Single target raiding (i.e., functionality of the [Breachingcharge mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1827241477))

# Known Issues

