Since v1.5 of the mod, there is a .json file called "customTools" in the mod's configuration directory. This file by default will contain a list of the tool material traits of every tool in the mod. Once it's generated the first time, the tools will always be made from what's read from this file, so you can customise them as you wish.

Other than customising what's there, if you completely remove a tool material from the file, they'll be removed from the mod! Equally, you can define new tool materials here too. So, say you want a hammer made of End Stone? Copy another material as template, change the material name to "End Stone", change the dependant material to be End Stone, change the colour to look more like End Stone and then change the other tool traits as you see fit. Done!

Here's all the different material properties you can add, and what they mean:

* **MaterialName**: This is the localised name of the material, and will later be suffixed with "Hammer" or "Excavator" for the tool's display name.
* **HarvestLevel**: The harvest level of the material. Vanilla pickaxes: Wood and Gold is 0, Stone is 1, Iron is 2 and Diamond is 3. (default = 1)
* **Durability**: The number of uses for the tools. (default = 500)
* **Efficiency**: The mining speed of the tools. Vanilla pickaxes: Wood is 2, Stone is 4, Iron is 6, Diamond is 8 and Gold is 12. (default = 1)
* **AttackDamage**: The damage the tools will deal when hitting an entity. (default = 2)
* **Enchantability**: The enchantability of the tools. Vanilla pickaxes: Wood is 15, Stone is 5, Iron is 14, Diamond is 10 and Gold is 22. (default = 0)
* **TextureColour**: The colour to overlay on the grey-scale hammer head texture. (from v1.6.4+ this can be a hexadecimal colour prefixed with "0x")
* **DependantOreDic**: An ore dictionary name of the material used in the tool head part of the crafting recipe.
* **DependantStackId**: A specific string item ID to use as the tool head part of the crafting recipe.
* **DependantStackMeta**: A specific integer item meta data to use alongside the DependantStackId to define a meta data for that item.

Note that a Dependant property MUST be used (it's needed to create the crafting recipe) and only either DependantOreDic or DependantStackId and DependantStackMeta need to be used. If both exist, DependantOreDic will take priority over the other. If using DependantStackId without DependantStackMeta, then the wildcard value will be used, and so any meta data value for that item can be used to craft the hammer.

The bare minimum properties required are MaterialName, TextureColour and either DependantOreDic or DependantStackId. The rest have default values which are shown in brackets after their descriptions above. However my special hammers (Mini Hammer, Mjolnir, Nether Star Hammer and Powered Hammer) don't have a TextureColour because they have their own custom texture and don't use the same model/texture as normal tools.