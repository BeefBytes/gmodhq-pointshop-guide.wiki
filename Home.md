# GmodHQ Pointshop Guide

This is a guide for creating Pointshop content for GmodHQ servers. 

**Required resources**
- [SWEP Construction Kit](https://steamcommunity.com/sharedfiles/filedetails/?id=109724869)
- [Pointshop content](https://steamcommunity.com/sharedfiles/filedetails/?id=1599490405)

## Selecting a model
Press `Q` and right click on a desired model, select `Copy to clipboard` to copy the model's path.

![](https://i.imgur.com/i2Co8OT.png)

## Using SWEP Construction Kit

In order to select SCK press `Q` and navigate to `Weapons` tab. Select `Other`, click on the tool:

![](https://i.imgur.com/mQJloRf.png)

- `Left click` to open the menu
- Navigate to `World Models` tab
- Change `element_name` to `base` and click `Add`
- Click on the newly added element and paste your model path in the `Model` field
- For the `Bone` field select `ValveBiped.Bip01_Head1`
- At the top of the menu select `Toggle thirdperson` option
- For the focus select `ValveBiped.Bip01_Head1`

You can now use the sliders to position the model correctly. Keep in mind the `Bone` may depend on what kind of content you're attempting to add. Any content that goes on player's head should use the `ValveBiped.Bip01_Head1` bone.
Once you're happy with the position of your model, select `Copy world model table to clipboard` at the bottom of the menu. 

![](https://i.imgur.com/DAXVs7W.png)

## Creating lua file for the Pointshop
Copy the [template file](https://github.com/BeefBytes/gmodhq-pointshop-guide/blob/master/hat_template.lua) and paste the SWEP tool contents into the copied template. Replace `SWEP` keyword with `ITEM`. Check [example file](https://github.com/BeefBytes/gmodhq-pointshop-guide/blob/master/hat_example.lua) if instructions were unclear.

### Naming conventions
TODO

## Testing your Pointshop content
TODO
