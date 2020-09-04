# The big list of bugs™️
Unlike small-time bugs that stay within the confines of a sticky note on my monitor, these bugs are either important or persistent enough to deserve a permanent position in this list. Not all of them are caused by my programming, some of it may be part of a plugin I use, in which case it takes much longer than usual to fix because I'm touching code I'm not used to.

There are also bugs caused by VRTK, these are bugs I cannot fix because updating the toolkit would undo my fixes, instead, I rely on submitting bug reports and waiting for an official patch. This strategy has proven so far to be slow but effective.

Refer to the Report Journal for progress updates on bugs.  
Solved bugs will be kept here for archival purposes, but bugs that were later proven to not be bugs will be removed.  
## Legend
### Importance
From least to most important:  
🟢 - Non-essential bug, does not affect gameplay, performance or stability.  
🟡 - This is a problem.  
🟠 - This is a problem that needs attention.  
🔴 - Oh god the game is on fire.  

### Status
✔ - Fixed  
🩹 - Patched (partial fix)  
🛠 - In-Progress  
🔜 - In to-do list  
❌ - Failed  

## The List
| Name| Description| Importance| Status|
| ------ | ------ | ------ | ------ |
| Propsurfing| Players can push themselves with props.| 🟠| 🩹|
| SideSlide| Players can double their speed by moving in a direction where two axises intersect.| 🟠| ✔|
| SingleOcclusion| Occlusion will sometimes only render on one eye.| 🟢| ✔|
| WeightProblems| High-Mass Objects behave like low-mass objects.| 🟡| ❌|
| CalculationJitter| Not a bug. The screen jitters when teleporting back into bounds.| 🟡| ✔|
| FeatherFall| If the players slides and falls off a set of stairs, fall speed is reduced greatly.| 🟢| ✔|
| ClimbCol| All collisions stop working while climbing.| 🟡| ❌|
| HeavyLeak| "Heavy" objects appear to randomly spike performance up to 40ms when touched| 🟠| ❌|
| MultiRender| Builds render in multipass instead of single, causes ghosting.| 🔴| 🔜|
| NAME| DESCRIPTION| ------ | 🔜|
| NAME| DESCRIPTION| ------ | 🔜|
| NAME| DESCRIPTION| ------ | 🔜|