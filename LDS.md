# Level Design Specifications - Level Dimensions
[Explain CSGs and why they allow for such mathematical perfection]  
Player dimensions are exactly 45cm width and max 2.5m hight.

Min height of 3m for all rooms! No head bumping!

## Hallways
| Item | Dimensions (Width)|
| ------ | ------ |
| Vent System| 1m|
| Crammed Hallway| 2m|
| Standard Hallway| 4m|
| Large Hallway| 6m|

## Doors
| Item | Dimensions|
| ------ | ------ |
| Door| 2x3m|
| Large Door| 3x4m|

## Bridges
| Item | Dimensions (width)|
| ------ | ------ |
| Minimun | 25cm|
| Recommended | 50cm|

## Stairs
| Item | Dimensions (Step Height)|
| ------ | ------ |
| Recommended | 10cm / 15cm|
| Maximun| ~45cm|

# Level Design Specifications - Lightmap Production  
## Directional Light Setup
* Must be set to mixed on scenes that include outdoors sections, baked when indoors.
* Real-Time Hard Shadows set to .75f strength.
* Make light 100% white instead of yellowish.

![](https://cdn.discordapp.com/attachments/727625891076898826/729837907220758528/unknown.png)

## Baking Setup
* Make it low-res, people won't notice and shadows are expensive.

![](https://cdn.discordapp.com/attachments/727625891076898826/729838654704451624/unknown.png)
![](https://cdn.discordapp.com/attachments/727625891076898826/729838764431507516/unknown.png)

## (Real Time) CSG Setup
* Select the map and click "Update Lightmap UVs".
* Make sure pack margin and "scale in lightmap" are not set to outrageously high numbers.
* (UNTESTED: Use Stich Seams)

![](https://cdn.discordapp.com/attachments/727625891076898826/729839671953326220/unknown.png)

# Level Design Specifications - PhyInteractable Setup
Sometimes VRTK devs are just incredibly nice <3  
[View Link to Details](https://github.com/ExtendRealityLtd/Tilia.Interactions.Interactables.Unity/issues/38)

# Level Design Specifications - Player Setup
lol what