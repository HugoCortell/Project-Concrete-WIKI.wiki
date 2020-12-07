# Report Journal 📜
Originally titled "Daily Report Journal" but later renamed due to doubts about commitment to such a time-consuming process.  
The language showcased here may not be optimal or even at times safe for work, this is a personal report.  
_**NOTE: There might be some reports that have the same day written, this is because my work time is 6pm to 6/9am.**_  

### Day 000 [00/00/0000]  
* This is a sample section, and this is its sample description.  
### Day 001 [29/06/2020]  
* Updated Unity to 2019.4.1f1 (LTS), this will be the version used for the entire project unless I were to encounter technical issues, in which case I will downgrade to 2018.X.X.  
* Downloaded VRTK4 Beta so I may tomorrow use the Tilia packages.
### Day 002 [30/06/2020]  
* Worked on docs, there is a lot of stuff to clear before moving onto Tilia, I believe I will do it tomorrow instead.
* Added GDD VS to CDD
### Day 003 [01/07/2020]  
* Emailed literally everyone in existence, even though it was a festive some people replied, with good info too.
* Worked some more on the TTD, now it has map layouts, also found a cool way to make maps that does not involve the dreaded PS.
* Set up the Vive, started testing on VRTK4 (which required a complete remake of all code up to this point).
* Experienced the very definition of documentation hell and also almost caused an explosion trying to set up the headset (dont ask).
### Day 004 [02/07/2020]  
* Started serious work on the CDD.  
* Found the "correct" documentation required to proceed with prototype development.  
* Secured the right to make the MDD on the wiki system, which will improve the quality of the MDD greatly.  
* Got the first functional build of the game (just you and a pair of poorly lit and glitchy floating hands)!  
* Begun work on both slide movement and interactables, progress is slow.  
* Started development on my own debug tools.  
### Day 005 [03/07/2020]  
* Simple locomotion is fully complete, now with sprinting.  
* Moved GDDVS to GDD.  
* Fixed collision issues with old system + added pseudo-body.  
* Begun work on simple climbing mechanics.  
* Testing on Real Time CSG has begun. Its quite good. Actually, its really really good.  
* Begun working on the final hand model and animation.  
### Day 006 [04/07/2020]  
* Begun work on bug fixing locomotion issues (vertical and horizontal speed combine at intersections)  
* Finished final hand model, collision models & animations. Implementation will take place at a later date.  
* Retrieved (oh yeah and also implemented) voice recognition code from archives.  
* Updated TDD with better deadline statuses 📆📆📆  
### Day 007 [05/07/2020]  
* Located the source of locomotion issues, the vertical (Y axis) has a multiplier malfunction. Begun work on fix.  
* Fully compatibilized HTC hardware with voice recognition, removed the req for a microphone from the TDD.  
* Completed the first fully functional ability. [Freeze](https://twitter.com/CortellHugo/status/1279940870595391489).
* Locomotion Improvement: "hand usage alternator", allows the player to enable or disable collisions on hands at will.
### Day 008 [06/07/2020]  
* Added new dev textures and heavily expanded the demo map.
* Added SSAO to camera in order to help with perception.
* Tested FXAA, due to the "dual camera" nature of VR, this proved inadequate.
* Added new page to wiki (tutorial on how versions work on the github wiki) + did some serious work on the TDD + Big List o' Bugs.
* Partially fixed prop surfing, will now only occur during velocity changes or direct pickups.
### Day 009 [07/07/2020]  
* Continued misc work on documentation after talking to Scott.
* Continued working on bugfixes (not much progress, but hopefully this will be the groundwork needed for a fix).
* Fixed occlusion bug, now it's only a tiny bit broken and that's ok.
* Did research on shaders, skyboxes and tweening.
### Day 010 [08/07/2020]  
* Started working on laser traps, killer lasers and (pro)anti-gravitational (lasers)fields.
* Custom gravity physics for the anti-gravitational fields has been finished, including an all-new object data system.
* Removed all shaders and started learning shader forge (the VFS-friendly version of Amplify Shader Editor).
### Day 011 [09/07/2020]  
* Finalized prototype laser shaders.
* Refactored all laser code for efficiency and removed all autoUV code, the new laser shader uses worldspace UVs.
* Continued progress on bugfixes.
### Day 012 [10/07/2020]  
* Major strides on bug fixing related to SideSlide. Nothing to show for it at the time being, but I am much closer to fixing it.  
* Preparing to create an online task list to "replace" my post-its, in all honestly, given how fluid development is when you have so many unknowns to account for, it will, with absolute certainty, be useless to me. But it will make the teachers happy I guess.  
* Finished Killer Laser, now with pushback and optimized longitude recalculation.  
* Learned the process for making meshes with the CSG system.  
### Day 012 [11/07/2020]  
* Lasers now calculate length independently from angle or rotation. Fantastic for level design.  
* ~More progress on the propsurfing bug, now the player can hold objects and run.~
* Updated all dependencies... manually. This involved remaking all of the player -related prefabs and code, which was mentally painful and physically sickening. It also destroyed all progress on the propsurfing bug, but it completely fixed the SideSlide bug.
* Having fixed the SideSlide bug is sufficient progress to prone taking all of tomorrow off. I god damn deserve it.
### Day 013 [13/07/2020]  
* What did I do today? Not much at all. The new SteamVR update broke my HTC and I have been refused support.
### Day 014 [15/07/2020]  
* The official statement by support is "go sort it out yourself and buy a new one".
* I have placed a new order and I'm now waiting on it.
### Day 015 [17/07/2020]  
* More work on documentation and assignments.
* Contacted HTC support instead of Steam support, they were able to help me narrow down the issue.
### Day 016 [20/07/2020]  
* More work on documentation, created LDD.
* Replacement arrives tomorrow mid-day.
### Day 017 [21/07/2020]  
* IM BACK BABY
* Finished 3D city backdrop, unhappy about UVs but unwilling to invest any further.
* Made progress with propsurfing bug, not yet fully fixed but functional enough for now.
* Updated player collisions to handle going up small hills.
* Run first-ever performance test, performance is staggeringly close to in-engine results, but it is far more stable.
### Day 018 [22/07/2020]  
* Worked more on the GDD.
* First true "static interactable"! A gate with a sliding level, exciting!
* Experimented with adding virtual weight to objects, thanks VRTK team!
* Implemented SpriteSheet animations.
### Day 019 [23/07/2020]  
* Worked more on the GDD, deadline is tomorrow.
* Continued work with emulated weight, distance-based ungrabbing. Not much progress so far.
### Day 020 [24/07/2020]  
* Implemented polymorphism, the modular trigger interaction system is now fully integrated. Thanks Willy!
* Continued work on emulated weight, more bugs are slowing down the process. But ill get there... eventually.
### Day 021 [25/07/2020]  
* Tested video compatibility. Sucess.
* Expanded on generic door code.
* Added buttons, like, springy buttons. The fun kind.
* Continued work on debugging the weight system, I think I narrowed down the suspects.
### Day 022 [26/07/2020]  
* Fixing on the physics system on the way. Unknown ETA.
### Day 023 [27/07/2020]  
* Improved trigger interaction system more.
* Added shader-compatible key items, shaders can be systematically animated by the trigger interaction system.
* Created generic "laser dissolve" shader. Standard for destructible key items.
* Edited MDD to replace god with a machine. Gosh I have been waiting so long to write this.
### Day 024 [28/07/2020]  
* [Managed to give an AI a stroke](https://twitter.com/CortellHugo/status/1288237246131380225).
* Worked on assignments.
* Added another bug to the bug list, what a productive day.
### Day 025 [29/07/2020]  
* Categorized all bugs and produced reports.
### Day 026 [30/07/2020]  
* Partially fixed the CalculationJitter bug, caused another one in the attempt but its a step in the right direction.
### Day 027 [31/07/2020]  
* Moved all narrative elements to its own separate document, it was hogging up too much space.
* General heavy work on documentation.
* Partial fix for WeightProblems bug. It now retains its weight but it appears to multiply upon rotation.
* Made the mentor pitch, like two weeks ahead. Because I had a great conversation with Glen that gave me the energy to do extra docs work!
### Day 028 [01/08/2020]  
* Initial implementation of character interaction system, it's awful but it's my very best.
### Day 029 [02/08/2020]  
* Character interaction system now has "branching" (linear) dialogue.
### Day 030 [03/08/2020]  
* Character interaction system now has physics interaction reactions (EG: Pick cardboard Hugo up and he will get grumpy).
* Heavy work on assignments. Like wow thats a lot of work I dont even understand.
### Day 031 [04/08/2020]  
* Fixed detection issues with character interactions.
* Updated GDD based on CDD feedback, thanks Chris.
### Day 031 [05/08/2020]  
* Wasted my time on Telby for a second time.
* Decided to render my art class animation, yet another mistake, I cannot work for the rest of the day due to the awful render times.
### Day 032 [06/08/2020] 
* Downgraded from multi-pass to single-pass rendering to improve performance and fix data handling issues on the Vive's hardware.
* Single-pass broke a lot of rendering stuff (oh no) but I am on the process of fixing it.
* Replaced Amplify Ambient Occlusion with Unity's post-processing stack.
* Replaced MSAAx4 for FXAA-F, except for "extreme graphics mode" which still uses MSAAx8.
### Day 033 [07/08/2020] 
* Implemented advanced, high-fidelity hands. They really add a lot of polish!
* Split collision concaves into convexes, it is an awful process and there will eventually be a day when someone makes a lot of money by making a tool that automates that. If only I knew python...
* Switched from real-time, post-process -based AO to baked AO, results both in quality and performance are fantastic.
### Day 034 [08/08/2020] 
* Continued work on kinematic physics, no progress was done.
### Day 035 [09/08/2020] 
* Action movies, like westerns, are great because they can make you scream. Call my code spaghetti western because yee-fucking-haw its as awful as this joke. Solution found for explosions, but at what cost? (Answer: 4ms somehow).
### Day 036 [10/08/2020] 
* Continued work on physics interactables.
* Improved freeze ability to work while grabbing.
### Day 037 [11/08/2020] 
* Successfully implemented custom airborne physics. Broke all collisions in the process lol.
### Day 038 [12/08/2020] 
* Fixed collisions, a single reference was missing lol.
### Day 039 [13/08/2020] 
* Worked on assignments.
### Day 040 [14/08/2020] 
* Worked on assignments.
* Made slideshow inside the game to save presentation time. Now I pray zoom does not break the voice recognition.
### Day 041 [15/08/2020] 
* Worked on assignments. Updated GDD too as part of it.
* Studied for management exams.
* Tested zoom, should work but I'm still spooked.
### Day 042 [16/08/2020] 
* Turns out discord breaks voice recognition. This won't be fixed, I cannot do anything about it.
* Finished all my assignments... I think... And hope.
### Day 043 [17/08/2020] 
* Fixed typos on slides, updated prototype.
### Day 044 [18/08/2020] 
* Rehearsed my presentation, oh lawrd its happening.
### Day 045 [19/08/2020] 
* Presentation went almost perfectly, a great success.
* Now I take a break and let my head cool for a bit. Even though I really should not.
### Day 046 [31/08/2020] 
* That break was wayy too long!
* Anyways, I have started by writing the necessary dialogue for the intro level, this will help me figure out how to go about making it.
### Day 047 [01/09/2020] 
* Updated all dependencies and worked out kinks.
* 70% done with intro level, all I need is the voice actor lines.
* 45% done with BCE1.
* Begun work on pusher trap, that pushes you.
### Day 048 [02/09/2020] 
* 69% (nice) done with BCE1, the traps are broken and lights need to be fine-tuned, but in terms of geometry, it's pretty much finished.
* Begun work on fixing lasers, fixed selective updates (it was only working in debug mode oops). I can't figure out the rest.
* Upgraded debug tools to help with ability unlocks. Which helps skip index overflows during testing.
### Day 049 [03/09/2020] 
* 70% done with BCE1 (basically all done), the pushers now work correctly thanks to Quin.
* Continued to optimize the baking process. Fucked it up somehow. Ouch. Help.
* Begun work on a system to disable collision of picked up objects.
* Finished early version of the menu, which includes an autosave system, loading system and code executed automatically depending on how much of the game has been completed (might be cool for an easter egg?).
* This marks, without taking the bugs into account, the bulk of the milestone complete. Yes, all of it in just four days, now watch me spend the rest of the time trying to fix a single fucking bug and failing at it.
### Day 050 [04/09/2020] 
* Begun work on a user guide, which covers common issues and how to troubleshoot them. I hope nobody breaks their PC messing with the registry.
* Finished laser code it now works 19 out of 20 times. (Lag can cause the player to clip, but this is a win on my book).
* Begun work on a "stream camera" that smooths the original display so its more palatable outside of VR, [it also comes with a copy of my face.](https://cdn.discordapp.com/attachments/716792975228665868/751666012587294780/unknown.png)
### Day 051 [05/09/2020] 
* Might have found the source of the bug that causes ghosting but was unable to recreate it later so I guess not.
* Streamed the game but nobody came
* Added "Unlocked Abilities" list to menu, easy way for player to remember what abilities they have unlocked and what their name is.
### Day 052 [06/09/2020] 
* Begun work on the second level (BCE2), it is 60% complete (needs final pass on geometry and is devoid of any audio or interactables).
* Created two custom PBR textures. An intercom and a tileable terminal. The second of which will be used in all backgrounds.
### Day 053 [08/09/2020] 
* Managed to enable logging, which gave me all sorts of strange insight. Most of it makes very little sense, like, at all.
* Ensured levels properly terminate the voice recognizer.
* Created new door type (4x3x2) and finally added audio capabilities to the gate behaviour (about time). Also new PBR mat and renovated BCE1 with background items.
### Day 054 [09/09/2020] 
* Fixed collision bugs on menu and BCE2, with much help from Ethan (VRTK4 dev) whom let me know that Unity has a bug that causes unprefabed objects to invalidate events.
### Day 055 [10/09/2020] 
* Fixed (partially) PBR rendering issues with my custom materials.
* Begun setup of cloud builds, so far they all seem to break.
* Reorganized layering so that stuff is no longer wack bro™
* Fixed lasers
### Day 056 [13/09/2020] 
* Re-asserted my goals for the project.
* I did heavy research into other games and realized I could never compete due to my poor and unpolished presentation, but was able to get myself unstuck from the cycle of panic and self-pity by realizing that this was never really meant to be a game but a showpiece for my development prowess and commitment.
### Day 057 [14/09/2020] 
* Worked on assignments (business class, came in handy that I had a realization about my project).
* Worked on some new shaders, decided to make some objects be models so I could have better UVs.
### Day 058 [15/09/2020] 
* Finished BCE2 for realizies this time guys
* Made some new art assets
* Created in-build debug system that allows the player to modify save data from the build (still needs regedit to activate)
* Begun work on BCE3, completed all base geometry.
### Day 059 [16/09/2020] 
* Begun work on core mechanics for BCE3, new trigger interactions, an entire shooting gallery (which I reckon is going to be a blast) and a simple introduction to antigrav lasers.
* Created "procedural papers" which is actually a spawner that randomizes a sprite and then its variables (such as rotation and scale), look great except for the non-functional lighting.
### Day 060 [17/09/2020] 
* Worked on reports for M1 deadline, delivered M1.
### Day 061 [18/09/2020] 
* Added animated sprites showing hand motions to make tutorial foolproof (TODO: Add a "how to run" spritesheet)
* Fixed all UVs on BCE3
* Continued work on fine details of BCE3, full testing to commence soon.
### Day 062 [20/09/2020] 
* Did not work yesterday due to "internal injuries" (aka hungover)
* Finished BCE3, about time.
* Begun designing BCE4.
### Day 063 [21/09/2020] 
* Begun work on BCE4, with many technical complications along the way.
* Attempted to integrate discord rich presence but then gave up due to awful documentation and terrible business practices.
* Created character model (V1) for The AI, its underdeveloped but it will do.
### Day 064 [22/09/2020] 
* Continued work on BCE4, got stalled by a bug with laser algorithms. 
* Wrote a lot of dialogue for BCE4.
* Presented the M1 build for review.
* Added "mic check" feature to menu.
### Day 065 [23/09/2020] 
* Made a tester discord server for when I release a build.
* Re-baked level 2 and Baked level 3, CPU.
* Made good progress on level 4, doom style keycard shenanigans going on.
* Had Quin help me simplify and fix my laser code (further testing will be done soon)
### Day 066 [24/09/2020] 
* Finalized BCE4 base geometry + UVs.
* Confirmed that the second challenge is officially fun. Quite easy, but fun.
### Day 067 [25/09/2020] 
* Balanced BCE4 (it's basically finished now)
* Added audio to BCE4, began loading up on generic movie "whoom" effects to make up for the lack of audio (ouch)
* Long overdue bug hunt and debug menu expansion.
### Day 068 [26/09/2020] 
* Begun work on BCE5, its got trains baby.
* Added occlusion culling, it works most of the time. I need it to work all of the time.
### Day 069 [27/09/2020] 
* Nice.
* Continued work on BCE5
* Lots of homework.
### Day 070 [29/09/2020] 
* Finished base geometry for BCE5
### Day 071 [30/09/2020] 
* Begun fixing UVs and adding details to BCE5, my best-looking map so far. Probably because its not a puzzle map.
* Manually sorted through 3/4 audio libraries I had loaded up on, several hundred sounds were listened to, but only about a dozen were kept.
* Added placeholder audio to intro
* Continued to expand user guide, begun writing README.
### Day 072 [1/10/2020] 
* Got told by Unity support that basically this is not their problem, go bother OpenXR or something.
* Did a last-ditch attempt to fix the multi-pass bug by updating the engine, it failed.
* Got playtesters too early and now they are just kind of sitting around.
### Day 073 [2/10/2020] 
* Complete change of plans and scope because of Unity not wanting to fix XR.
* Begun writing emails to everybody about the topic. A lot of stuff is happening.
### Day 074 [5/10/2020] 
* Took the weekend (mostly) off to prevent death by anxiety.
* Figured out the issue comes from a race condition, but I can't fix it myself because I don't know if it's safe to fix.
### Day 075 [6/10/2020] 
* Re-exported city map as FBX (broke it a bit in the process but whatever) to fix source control issues.
* Cloud buidls now work too.
* Met with Mr. Hwang so I could understand & sort out the legal paper work to get my own (non-vfs) voice actors.
### Day 076 [7/10/2020] 
* Wrote the necessary reports from M2, with extra salt for no reason.
* Playtested the whole game (except intro cause I dont want to fall asleep)
* Did some quick fixes based on playtest results, such as making the BCE4 door faster and making debug menu reload compatible with the tech demo level.
### Day 077 [8/10/2020] 
* M2 related last-minute bug fixes & extras.
* Expanded debug tools, now with a "difficult part skipper" for filthy casuals.
* Yeah just minor bug fixes, ensuring M2 is ready for submission y'know.
### Day 078 [12/10/2020] 
* Added reaction sounds to abilities, now you can tell if they worked.
* Used playtester feedback to improve level 1.
### Day 079 [13/10/2020] 
* Begun work on level 6, its looking good.
* Randomized Shelf Item Placement (Because yes)
* Fixed lasers (kind of, they work but they are still buggy
### Day 080 [14/10/2020] 
* Continued work on level 6 ([plus did a great physics test](https://twitter.com/CortellHugo/status/1316468233734684673))
* Fixed shelf item remover
### Day 081 [15/10/2020] 
* Added promotional content to voice actor submission form ([Link](https://cdn.discordapp.com/attachments/716792975228665868/766442530480586772/delete.png))
* Added collision boxes (real ones) to lasers, did not really do much but hey it does not break anything so ill keep it for now.
* Begun work on new ability, boost. It lets you rocketjump for a single puzzle or so.
* Continued work on level 6.
* Updated menu to ensure (but sadly not enforce) system compatibility before proceeding with any game mode.
### Day 082 [16/10/2020] 
* Level 6 still needs to be fine-tuned but I have already [started work on level 7](https://twitter.com/CortellHugo/status/1317294432992088064).
### Day 083 [17/10/2020] 
* Level 7 is mostly complete, already did polish pass for lighting and UVs (although lights have mapping issues, I should talk to the RCSG guys about it)
* Begun work on adding levers, by all means, they work, except they don't.
* Received feedback from multiple sources and modified the voice actor submission form accordingly.
* Did final bake for level 6 (which is not final but it sure took time).
### Day 084 [20/10/2020] 
* Finnaly go working levers!
### Day 085 [22/10/2020] 
* Begun work on implementing IK for a horror level, made a new AI model.
### Day 086 [23/10/2020] 
* Decided to drop the idea of a horror level, it does not fit and would be too expensive.
* Begun designing level 9, even though I should be doing 8 lol.
### Day 087 [24/10/2020] 
* Added cut content section to wiki. [View CC](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/CC) 
* Begun work on level 8. Its an ammo depo.
* Created new "conveyor belt" shader, its literally just scrolling textures.
* Begun work on turret AI.
* Created line renderer -based sniper laser. (It actually looks great)
### Day 088 [25/10/2020] 
* Continued work on level 8.
### Day 089 [26/10/2020] 
* Continued work on level 8.
* Fixed targeting for turrets.
### Day 090 [27/10/2020] 
* ~~Added the first particle system to the game. A muzzle flash.~~ Then lost it thanks to a crash.
* Got the flash FX back in, I saved this time.
* Did two more interviews (and survived one surprise inspection).
* Fixed collision issues with tram (head bumps).
* Made level 3 easier (now you only need to hit one of four targets to proceed).
* Begun process of creating unique graffiti for specific levels, it actually looks good?
### Day 091 [28/10/2020] 
* Continued work on level 8.
* Had an Eureka moment that lead me to essentially finalizing turrets. They just need some tweaking now.
* Fully uninstalled autodesk genuine malware, I hope.
* Added new ability: Shield. Adding custom shaders with it too.
### Day 091 [28/10/2020] 
* Continued work on level 8. It is essentially finished now.
* Made shield easier to use (bigger).
* Ensured all levels had the correct transitions.
### Day 092 [29/10/2020] 
* Delivered M3, we are in Alpha now.
* Had to showcase the game to several people (total of four showcases, each lasting around 45 minutes).
### Day 093 [30/10/2020] 
* Updating a prefab used in level geometry resulted in much of the earlier level geometry being damaged. Had to be rebuilt.
* Created some new detail sprites for level 5.
* One out of three voice actors have signed the DAC, hurray. Thanks Edu!
* Had to re-bake 4 maps, which took several hours.
### Day 094 [31/10/2020] 
* Did first pass on QA for dialogue.
* Added "skip" feature to the start game button.
* Finalized the ability roster, it's disappointingly small but oh well.
### Day 095 [2/11/2020] 
* Did not voluntarily take the weekend off. I swear.
* Updated GDD with starting comment and details on BCE9.
* Begun work on BCE9.
### Day 096 [3/11/2020] 
* Second voice actor acquired.
* Continued work on BCE9, excited to continue developing that railway gun.
### Day 097 [4/11/2020] 
* Minor progress on BCE9, was out of action for the grand majority of the time due to injury.
* Added rotating valve that lets you adjust the elevation of the turret.
### Day 098 [5/11/2020] 
* Orange alert level in my area, walls & ceilings were damaged, had to spend more time keeping buckets empty than working. 
* Minor progress on BCE9.
### Day 099 [6/11/2020] 
* Continued work on BCE9.
### Day 100 [7/11/2020] 
* Day 100! Yay!
* Continued work on BCE9.
* Begun research on improving static lighting (not baked, static)
### Day 101 [8/11/2020] 
* Continued work on BCE9. 90% Done with base geometry, although much refinement work is left.
### Day 102 [9/11/2020] 
* Finished base geometry for BCE9.
* Continued efforts to ensure voice acting is delivered in time. 
### Day 103 [10/11/2020] 
* Begun work on the [Industry Night Plan](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/INP).
* Fixed geometry issues on BCE2
* Fixed player ability settings on every level (players started with the wrong abilities)
* Begun designing BCE10, the grand (and honestly rushed and a tad disappointing) finale. 
* Implemented voice lines for level 1 and 2
* All voice actors have signed the DAC, most legal paperwork is done.
### Day 104 [11/11/2020] 
* Metric ton of paperwork and legal stuff, these requirements are too specific!
* Implemented VO for level 7, although I'm still missing some lines.
* Fixed bug on level 7 where you could load level 8 by spamming the data key.
### Day 105 [12/11/2020] 
* Literally went through the Vietnam of legal stuff, _the trees speak small print_, but everyone was happy in the end!
* Begun designing and making level 10.
### Day 106 [13/11/2020] 
* Continued work on level 10.
* Finished writing lines for level 8 and 9.
### Day 107 [14/11/2020] 
* Finished base geometry for level 10. It's a very basic level.
* ~~Fixed objects being too light on level 3, required the addition of all-new physics code which is dreadfully hacky because it was made in two hours. The last two hours of the day to be more specific.~~
* Did not work. Dirty fix it is, it's not like I got an entire dev team behind me to remake the engine when the physics break. 
### Day 108 [15/11/2020] 
* Finished writing dialogue for the whole game. Now is the time for implementation and bugfixes.
* Made player run at native resolution (on borderless windowed because fullscreen is for evil developers).
* Fixed issue where cortana would not work while the app was unselected, now the entire app stops working when unselected.
* Tried to have the game render the VFS logo as per request, was unable to because of technical difficulties with the engine. I am baffled at how poorly thought-out this was, this is incredible. 
### Day 109 [16/11/2020] 
* Made my own rudimentary splash screen by abusing quirks in the engine, I refuse to waste more time on this. 
* Begun work on credits section.
* Finished all legal paperwork, sent it in for final check.
* Did a bunch of minor tasks.
### Day 110 [17/11/2020] 
* Begun work with Quin to fix the laser bug, things look promising.
* Fixed bug with turrets shooting too early, it had to do with optimization: Basically, the turret stops updating its info when you are outside of its range, but it never bothers to do a final refresh before that, which means it keeps the "hit count" stored until you next step into bounds.
* Begun to tweak intro level to match custom audio lines.
* Fixed intro issues, github at it again.
* Streamed the whole game from start to finish, due to the lack of audio on some levels, it only took like 40 minutes!
### Day 111 [18/11/2020] 
* Added image to BCE3 which explains the correct Order of Operations. There is NO WAY players can get confused anymore.
* Fixed several minor bugs.
* Expanded on "streaming tools" so the game is easier to record, getting ready for that trailer!
* Implemented all audio for TRHEE entire levels and added some extra lines for another four. This leaves just one level before it's all done.
* Dislocated a shoulder preventing my cat from eating plastic.
* Improved dialogue text rendering. 
### Day 112 [19/11/2020] 
* Continued with minor improvements to audio.
* THE LASER BUG IS FINALLY FULLY FIXED, THANK YOU QUIN.
* Played the entire game through and through and wrote down every single tiny mistake that needed to be fixed.
* Begun recording footage for trailer.
* Continued to tweak tram section so its got less "free space". Changed the way audio is handled.
### Day 113 [20/11/2020] 
* Re-baked a bunch of levels, took a lot of time.
* Streamed the whole game, lasted an hour and a half (half-hour can be cut out for industry night).
* Fixed collision issues with level 9, Fixed UVs on level 2.
* Fix vent on level 9, by removing it.
* Begun making trailer.
### Day 114 [21/11/2020] 
* Continued editing trailer.
* Finished Alpha Report (my fingers still hurt).
* Removed ability to push. It was never useful enough. 
* VRTK introduced a new bug. I cant even. No. Stop.
* Made [30 second gameplay sample video](https://twitter.com/CortellHugo/status/1330403725140242432) as per request. 
### Day 115 [22/11/2020] 
* Continued editing trailer.
* Got 28 game screenshots (from a selection of 58). Selected the four I liked the most.
### Day 116 [23/11/2020] 
* Broke the entire project trying not to break it. I cloned it back.
### Day 117 [24/11/2020] 
* Alpha Presentation
* Continued editing trailer
### Day 118 [25/11/2020] 
* Found a fix for the VRTK gimbal lock bug. Thank you fox. 
* Making push towards other bug.
### Day 119 [26/11/2020] 
* Small update to menu.
* Final Beta build.
* Continued to work on trailer. Today was a good day.
### Day 120 [27/11/2020] 
* I got so piled-up with video editing and trying to meet the requirements of three different (and conflicting!) pitch and play asset lists that I kind of forgot to update this until the 4th. Oopsies.
* Continued working on trailer.
### Day 121 [28/11/2020] 
* Continued working on trailer.
### Day 122 [29/11/2020] 
* Continued working on trailer and teaser.
### Day 123 [30/11/2020] 
* Continued working on trailer and teaser.
### Day 124 [1/12/2020] 
* Continued working on trailer, teaser and other pitch and play assets.
### Day 125 [2/12/2020] 
* Continued working on Teaser and other pitch and play assets.
### Day 125 [3/12/2020] 
* Finished working on pitch and play assets.
* Had to submit the final build early because one file says by the 4th and another by the 9th.
* I guess this is it. There is still some more work left but development is done. Okay.