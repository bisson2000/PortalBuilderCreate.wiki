Welcome to the PortalBuilderCreate wiki!

Here is an example portalbuildercreate-common.json file where 2 custom portals are defined. The first one links the overworld with the nether. The second one links the nether with the end.
```json
/*
 * Configuration file for portalbuildercreate
 * You can leave this comment in the file
 * 
 * Parameters explained:
 * @Required: frameBlock 			 The block used to create the portal frame. Must be in format modid:block_name. E.g.: minecraft:diamond_block
 * @Required: igniter 				 The item/block/fluid used to ignite the Portal. Must be in format modid:block_name. E.g.: minecraft:fire
 * @Required: fromDim 				 The dimension from which the portal starts. Must be in format modid:dim_name. E.g.: minecraft:overworld
 * @Required: toDim 				 The dimension from which the portal ends. Must be in format modid:dim_name. E.g.: minecraft:the_nether
 * @Required: rgb 					 The color of the portal. Red, Green and Blue values must be between 0 and 255
 * @Optional: onlyIgniteInFromDim 	 True by default. True if a portal can only be ignited in one of its targeted dim. For example, if the value is set to false, then a portal that links minecraft:the_end and minecraft:the_nether can be activated in minecraft:overworld
 * @Optional: isFlatPortal 			 False by default. False means the portal is vertical, like the nether portal. True means the portal is horizontal, like the end portal
 * @Optional: forceSize 			 False by default. If the portal is required to have a specific size and match the width and height specified
 * @Optional: showCredits 			 False by default. If the player will view credits when traversing the portal
 * 
 * The portals are specified as objects, in a list
 * Example how the json should look like
 * [
 *     { 
 *         "frameBlock": "minecraft:diamond_block", 
 *         "igniter": "minecraft:lava", 
 *         "fromDim": "minecraft:overworld", 
 *         "toDim": "minecraft:the_nether", 
 *         "r": 255, 
 *         "g": 0, 
 *         "b": 0, 
 *         "onlyIgniteInDims": true, 
 *         "isFlatPortal": false, 
 *         "forceSize": false, 
 *         "forcedSizeWidth": 0, 
 *         "forcedSizeHeight": 0, 
 *         "showCredits": true 
 *     }, 
 *     { 
 *         "frameBlock": "minecraft:diamond_ore", 
 *         "igniter": "minecraft:ender_eye", 
 *         "fromDim": "minecraft:the_nether", 
 *         "toDim": "minecraft:the_end", 
 *         "r": 0, 
 *         "g": 0, 
 *         "b": 255, 
 *         "onlyIgniteInDims": true, 
 *         "isFlatPortal": false, 
 *         "forceSize": true, 
 *         "forcedSizeWidth": 4, 
 *         "forcedSizeHeight": 5, 
 *         "showCredits": false 
 *     } 
 * ] 
 */
[
  {
    "frameBlock": "minecraft:diamond_block",
    "igniter": "minecraft:fire",
    "fromDim": "minecraft:overworld",
    "toDim": "minecraft:the_nether",
    "r": 255,
    "g": 0,
    "b": 0,
    "onlyIgniteInDims": true,
    "isFlatPortal": false,
    "forceSize": false,
    "forcedSizeWidth": 0,
    "forcedSizeHeight": 0,
    "showCredits": false
  },
  {
    "frameBlock": "minecraft:diamond_ore",
    "igniter": "minecraft:fire",
    "fromDim": "minecraft:the_nether",
    "toDim": "minecraft:the_end",
    "r": 0,
    "g": 0,
    "b": 255,
    "onlyIgniteInDims": true,
    "isFlatPortal": false,
    "forceSize": false,
    "forcedSizeWidth": 0,
    "forcedSizeHeight": 0,
    "showCredits": false
  }
]
```
