# Level Design Specifications - Level Dimensions
[Explain CSGs and why they allow for such mathematical perfection]
Player dimensions are 45cm width and ~180cm height.

Min height of 3m for all rooms! No head bumping!

## Hallways
| Item | Dimensions (Width)|
| ------ | ------ |
| Crammed Hallway| 1m|
| Standard Hallway| 2m|
| Large Hallway| 4m|

## Doors
| Item | Dimensions|
| ------ | ------ |
| Door| 1x2m|
| Double Door| 2x2m|
| Large Door| 2x3m / 3x3m|
| XL Doors| 4x3m|

## Bridges
| Item | Dimensions (width)|
| ------ | ------ |
| Minimun | 25cm|
| Recommended | 50cm|

## Stairs
| Item | Dimensions (Step Height)|
| ------ | ------ |
| Recommended | 10cm / 15cm|
| Maximun| 20cm|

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