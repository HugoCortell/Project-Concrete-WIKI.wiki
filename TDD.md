# Technical Design Document 💾  
## Index
The index contains all the relevant parts of the document in order to allow you access to specific sections with ease.  
Below you will find all the section titulars and any especially important micro-sections within a section.
 
* [Technical Design Document - General](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---general)
* * [Tools - Software (General)](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#tools--software-general)
* * [MOVED: Milestones](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/Milestones)
* * [Design Implementation](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#design-implementation)
* * [Assets List](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#assets-list)
* [Technical Design Document - Programming Conventions](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---programming-conventions)
* [Technical Design Document - VRTK](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---vrtk)
* [Technical Design Document - Mechanics Breakdown](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---mechanics-breakdown)
* [MOVED: - Level Breakdown](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/LDD)
* [Technical Design Document - User Experience](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---user-experience)
* [Technical Design Document - Testing Plan](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---testing-plan)
* [Technical Design Document - Technical Risks](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---technical-risks)

# Technical Design Document - General
This Technical Design Document includes all details necessary to understand a general overview of resource utilization and execution of design ideals listed on the Game Design Document.  
## Light Summary Description
Project Concrete is a first-person (HTC-Vive) VR light-platforming puzzle game.  
The game consists of utilizing special abilities in order to solve puzzles, most of them involving deadly hazards and physics objects.  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/730124421699862549/delete.png" width="420">

## Similar titles
[Watching Paint Dry: The Game](https://www.moddb.com/mods/watching-paint-dry-the-game) - Story direction  
[Source Engine Games](https://developer.valvesoftware.com/wiki/Source) - Physics Interactions and puzzle-solving design  
[Pavlov VR](https://store.steampowered.com/app/555160/Pavlov_VR/) - VR movement scheme  

## Engine Evaluation & Target Platform  
Unity is indisputably the best choice for our project, every team member has experience with the engine and at least a basic understanding of C#.  
Not just that, but Unity has much more free and open third-party content than any other engine on the open market today, third-party tools, plugins and assets are essential to our development plan if we wish to meet our deadlines.  

As for our target platform, we will target Windows 10 HTC Vive users for two reasons:  
* We do not have the resources to accommodate a wider range of VR headsets.  
* Windows 10 is necessary for voice recognition to function due to system dependencies.  

## Pillars of Design & Development  
These pillars are the ones that guide the decision making of every team member when developing the game.  
### Know Your Weaknesses  
Nobody is perfect, in fact, most people are only good at a very small range of things.  
Know what your weaknesses are and either work around them or find a way to close the gap.  
> If you know the enemy and know yourself, you need not fear the result of a hundred battles. If you know yourself but not the enemy, for every victory gained you will also suffer a defeat. If you know neither the enemy nor yourself, you will succumb in every battle.
### Keep. It. Simple.  
When making documents, use swift, sharp words.  
When translating the documents into gameplay, use simple, easy to comprehend and modify rules.  
### Limit Information  
The game's ambience thrives on the lack of information, the fear of the unknown is a very powerful tool that should be pushed to the limit whenever possible.  
Big things can be built out of small things. What you dont say speaks more than what you do.  
### Serve The System  
This is a VR title, blindly translating tropes of game design of other genres and platforms into the game will lead only to ruin.  
Ensure that all makes sense within the environment it is being built in. If it cannot be translated over, then create a whole new system to replace it.
> A victorious army first obtains conditions for victory, then seeks to do battle. A defeated army first seeks to do battle, then obtains conditions for victory.

## Tools - Hardware
| Item | Price Range (USD)|
| ------ | ------ |
| VR-Ready Computer| 500 - 1500|
| Microsoft Windows 10| 150|
| Original HTC Vive| 250 - 800|
## Tools - Hardware - Minimun System Specifications
| Item | Model|
| ------ | ------ |
| OS| Windows 10|
| Processor| Intel Core i5-4590|
| Graphics| NVIDIA GeForce GTX 970|
| Memory| 4GB DDR3|
| Storage| 15GB Free|

## Tools- Software (General)
In terms of software, our team is committed to utilizing free, open-source tools whenever possible.  

| Item | Price Range (USD)|
| ------ | ------ |
| Unity| FREE|
| Discord| FREE|
| Github| FREE|
| Visual Studio Community| FREE|
### Tools - Software - Art, Visuals & Audio
| Item | Price Range (USD)|
| ------ | ------ |
| GIMP| FREE|
| Materialize| FREE|
| Audacity| FREE|
| Shotcut| FREE|
| Blender| FREE|
### Tools - Software - Unity Plugins & Third-Party Content  
Due to time constraints, heavy usage of third party plugins and content will be utilized to most effectively implement assets into the game without the expenditure of manpower.

| Item | Link| Reasoning|
| ------ | ------ | ------ |
| VRTK 4| [Link](https://www.vrtk.io/)| Base for all VR-related content|
| HOTween V2| [Link](http://dotween.demigiant.com/)| Allows for a superior animation workflow|
| Realtime CSG| [Link](https://realtimecsg.com/index.html)| Primary level design tool|
| HoloShield| [Link](https://github.com/AdultLink/HoloShield)| Used to replace low quality self-made laser shaders|
| ShaderForge| [Link](https://github.com/FreyaHolmer/ShaderForge)| Makes shader creation easier|
| AllSkyFree | [Link](https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014)| Used to replace the default skyboxes on levels|

## Design Implementation
This section includes details about the implementation (both as a general overview and programming specifics) of the contents stated in the Game Design Document.
### Implementation of Voice Recognition Library  
For the voice recognition library, I will be using the windows 10 built-in "Cortana" system comes with all standard versions of Unity.  
Unlike most other code, voice recognition -related lines will use `cases` instead of `if statements` in order to comply with programming standards presented by Microsoft on their documentation.

Design-wise, *all voice commands will be made to be executed with no more than **a single word***, anything more would be overcomplicated both on a technical level in terms of response-time performance and in terms of the end user's experience.
### Folder Structure
***NOTE:** The folder structure will be made for ease of development, some items might be located near other relevant items instead of the default designated location.*  

```YAML
 Assets
    ├───Art
    │   ├───2D
    │   │   ├───Materials
    │   │   ├───Other
    │   │   ├───Sprites
    │   │   │   ├───Animated
    │   │   │   └───Static
    │   │   └───UI
    │   └───3D
    │       ├───Animations
    │       └───Models
    ├───Audio
    │   ├───SFX
    │   │   ├───Player
    │   │   └───World
    │   └───VO
    │       ├───AI
    │       ├───GOD
    │       └───Others
    ├───Scenes
    │   └───[Scenes]
    ├───Scripts
    │   └───[Function-Specific]
    └───[Plugin Folders]
```
### Preferred File Format & Naming Convention
The naming convention will be quite simple, anything goes as long as it is descriptive of its contents and it capitalizes each word.  
Example: `PlayerCameraGraphicSettingsAlternator.cs` or `ControllerLeftPadButtonPress.png`.  

File formats will be as follows whenever possible:
| Format Type| Extension|
| ------ | ------ |
| Images (+ animated)| .png .gif|
| Audio| .wav .ogg|
| Video| .webm|

## Assets list
Due to the combination of superb design tools and an architectural style that thrives on simplicity, the amount of assets is lower than usual.  
The game is also influenced by the design philosophy of immersive sims, one-off rules and level-specific content is to be avoided at all costs, this means that there won't be much in terms of level-specific content.  

### Assets list 2D
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| N/A| Misc animated sprites| ~4|
| N/A| Poster Artwork| ~12|
| N/A| Generic Materials| ~40|
| N/A| Custom Shaders| ~8|
| cell | cell | cell |

### Assets list 3D
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| N/A| Playermodels| 1|
| Tram Ride| City| 1|

### Assets list Audio & Video
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| N/A | Instructional Videos| ~12|
| N/A| Voice Lines| ~45|
| N/A| Physics Sounds| ~8|

### Levels
| Section| Ammount|
| ------ | ------ |
| Intro| 2|
| Tutorials| ~3|
| Section One| ~5|
| Section Two| ~4|

# Technical Design Document - Programming Conventions
## The Priorities
The golden rule: Readable, Fast, Simple.  
The priority in this order.

Keeping it readable will mean that I will be able to edit ancient code with ease, knowing what each section of the code does at any given time.  
Keeping it fast will mean that players wont vomit all over the floor when they play the game, VR games must be well optimized from the get-go.  
Keeping it simple is not very important given that all will be extensively documented, but it will mean that modifications and recycling will be easier.  

## Architecture
Unity is designed to facilitate OOP, there is no reason to go against such methods.  
This is also the most common form of architecture according to my peers, thus it makes sense to learn this if I wish to further my career.

## Rules, conventions and schemes
Examples of code will be either on the line itself or right below it depending on size.  

* All non-function variables should use pascal alongside upper camel case (PascalCase), for example: `_ThisIsAVariable`.
* Every discernible section of code should have a titular, notations beyond that are recommended but not necessary.
```cs
    // Trigger-based stuff
    private void OnTriggerEnter(Collider col)
    {
        // Player-Specific, position reset
         if(col.transform.root.tag == "Player")
        {
            col.transform.root.transform.position = Vector3.zero;
            Debug.Log("<color=red>[A]KillZ:</color> The player fell and was placed at position ZERO!");
        }
        
        // Deletion of all else
        Debug.Log("<color=red>[A]KillZ:</color> An object has fallen and been destroyed!" + " (" + col + ")");
        Destroy(col.gameObject);
    }

/// Nobody up until release noticed that this code would not actually work if it were used.
```
* The usage of `Update` is to be avoided at all costs, when possible replace it with a self-calling delayed function.
* The usage of `Type.Find` outside of awake is also to be avoided at all costs, unless absolutely necessary for reasons such as automation.
* If a function only leads to one line of code, then it must all be written in one line using lambda.
* Similarly, If an `if` statement leads to only one line of code, then it must all be written in one line.

# Technical Design Document - VRTK
VRTK is immense and very complex, all mechanics and features utilize it to some degree, so I will only give a very light overview of its capabilities and the extent at which I utilize it.  

## Character Setup
For starters, I use the XR camera rig alongside the tracked alias.  
This handles rendering in VR, camera movement and real-time camera and location calculations plus updating the data received by the HTC lighthouses.

This is followed by the pseudo-body, it handles the physics and collisions of the player and ensures that physical movement is both translated and properly adapted to the VR environment.  
Next on is the axis move component, this does exactly as the name implies and handles translating trackpad data to character controller inputs for the pseudo body to manage.

After it are the controller mapping objects, they are game objects with scripts that track the custom inputs I create through the unity event system.

Finally, there is the climbing component, it handles climbing.

# Technical Design Document - Mechanics Breakdown  
## Speech-Specific Interaction  
Speech recognition utilizes the (Windows 10 -exclusive) Cortana speech recognition system (alongside Linq for syntax reasons).  

To my understanding, Cortana is always actively listening to you (even if you disable it on the settings), Project Concrete takes advantage of that and makes it assign any recognized words on a temporal variable. (The game does not keep any logs).  
Multiple scripts with multiple keywords which have different levels of "certainty before logging" may all exist within the same level.  

Once the string has been assigned, the game will check (be it actively every frame or passively once-per-word) that string against the array of "Keywords", if they both match, it will then execute any code inside that if statement.  
In concept, it is incredibly simple! Though in reality, it takes a lot of work to ensure a certain level of quality.  

### Accents & Interpretation
By default, Cortana is told to log any words regardless of the certainty level.  
This may seem like a poor choice but the truth is that Cortana will always favour the highest certainty interpretation, I am just lowering the barrier in case that the highest certainty interpretation is "too low" to be logged.  
This is fantastic for people with accents, during testing I found that people with very dense accents would only need to raise their voice a little bit more in order to have accurate interpretation. This is further helped by a smart choice of design that ensures no two keywords sound too similar.

To my understanding, Cortana is also given specialized libraries to handle accents based on the OS's native language.  

### Character Interactions
Ability Invocation does not have its own section because it works exactly as described previously, but character interactions work in a slightly different manner. 

I prefer to describe the character interactions as "branching" but the truth is that they are linear, the player will only ever unlock one piece of dialogue at a time and there won't be sections where there are multiple choices. This was a deliberate decision (originally being a feature but later removed) due to cost concerns.  
The game does not heavily rely on character dialogue for feedback, story content or else. As such, it would be silly to spend the time writing and then implementing the voice actor recordings just for a small amount of value.

The script in charge of "Speech Interactions" is a very complex set of logic which heavily relies on its many arrays that keep track of which interactions are valid.  

As is to be expected, the set of arrays begins with a string array that contains all keywords.  
It is then followed by an array boolean that checks if a keyword can be called (if recognized but `_CanBeCalled` is false, it will not execute).  
Afterwards, there is `_HasBeenCalled`, it is kept separate from `_CanBeCalled` because multiple "follow-ups" may be chained, meaning that not all keywords that cannot be called have already been called.  
Then we have the "Key Lines", this is just the Text Mesh Pro renderers, individual array indexes may be disabled and re-enabled as needed.  
We also have `_LeadUp`, this is an `int` array which its position matches that of the keyword but its value points to the next keyword that should be unlocked after being called. All that has no followup points to zero and is then invalidated.  
Finally, we have the "Voice Clips", this contains all audio clips that are to be played.  

This may seem like a lot of arrays, that is because it is.  
But this is all with good reason, it ensures that all is kept within the domain of a single instance of Cortana and will thus reduce performance losses at the cost of memory, the instance shuts down upon completion of all dialogue or at specific triggers.  
I also believe that it is necessary to have this large set of arrays due to the complex nature of branching (linear) dialogue.  

## Abilities  
Abilities are the player's superpowers, they are presented as bionic enhancements/extensions.  
Originally there were a lot more abilities (many of which had been programmed), but were taken out to avoid excessive redundancy. 

### Freeze  
Freeze is really straightforward and simple, requiring less than 20 lines of (new) code in total. There won't be a diagram for this one.

Using events, the game will store in a list every game object that is currently being picked up by the player.  
If the player uses the voice recognition to activate the ability, it will run a `foreach` item in the list and disable/enable its rigid body gravity.  
### Boost
Boost allows the player to propel itself in an arch at great distances.

The player is physics-based which means that propelling the player forward is as easy as utilizing `_Rigidbody.AddExplosionForce`, however, getting the position _behind_ the player (where the explosion will emerge from) is much harder to get because "forward" is based on the direction the player is looking at, not the rigidbody.

This is where Vector3.Cross comes from, by utilizing the (inverse) "left hand rule", we can get the position behind the player by combining `Vector3.Up` and `_HeadAnchor.transform.right`, then adding the position of the head anchor (the player's head) to the result).  
<img src="https://docs.unity3d.com/StaticFiles/ScriptRefImages/LeftHandRuleDiagram.png" width="420">  
This setup allows the entire function to be one line long and avoids unecessary references.

### Shield
Shield allows the player to summon a kinetic energy shield that blocks incoming projectiles.  
Unlike other abilities, Shield is not self-contained, instead its code is broken between the actual Shield and the AI scripts.

For starters, the Shield Manager controls and keeps track of the shield's state, which is no more than a series of invoke functions which flick booleans and modify shader data. The shield's game object has its own tag, which lets the AI turret (which ignores the shield and will only track the player itself) know that when a raycast ray has hit the shield, it must trigger a public function on the Shield Manager (which will simply modify shader data to show the shield as damaged, play some audio and then wait for a cooldown) rather than deal damage to the player.

Its logic is very simple and very linear, however, it is capable of handeling unexpected circumstances such as the player being shot while the cooldown is active. During this time, the collider on the shield is disabled, which means it wont be registered by any raycast, thus eliminating the possibility of a cooldown being called twice.

## Physics Interactables
Physics Interactables are game objects which contain physics and will execute code when grabbed or otherwise interacted with.  
The simplest example of this is a grabbable cube, it's just an object that can either be pushed around, thrown or grabbed by the player.  

The majority of physics interactables utilize "Point Accuracy" which allows the player to grab said object at the nearest intersection point of the colliders. This enables a higher fidelity of interactions at the cost of minimal performance lost.  
Very small objects (such as sliders) will use the transform directly instead of point accuracy because there is no visible difference due to size.  

Physics Interactables that are meant to represent larger, heavier objects will have "emulated weight", it is unrealistic for large objects to become weightless when picked up (as small objects do, they become kinematic) but it is also highly unrealistic to expect a small team with little programming know-how to be able to produce in just a few months the code required to simulate weight in VR to a similar spec to games such as BoneWorks (which took several years and an entire programming team to make).  
Instead, the game emulates the illusion of weight by modifying the drag velocity of larger objects, this makes actions such as lifting and dragging objects require more momentum than smaller objects.  

The only flaw to adjusting the drag velocity of larger objects is the fact that an object's position and the player's controller position will very often be off-sync, this is an issue caused by the fact that even though momentum can be tracked and translated into the game, the output velocity cant be translated back out into real-life (not without exoskeletons at least).  
This can be solved in a number of ways, the most common is to very slowly lerp the position of the object into the player's hand whilst still retaining and abiding by rigidbody mass. The issue to this approach is that it partially nullifies the entire point of adding weight and can be easily exploited in environments with verticality.  
As such, Project Concrete opts to instead have the game automatically force the player to ungrab an object after a specific amount of distance is set between the object's grab point and the player's controller position.

All physics interactables include a script inside of their collider called "Object Data", it stores any references necessary alongside other misc data that might be needed on runtime. This is also needed to ensure there are no hierarchy errors when trying to find the parent.  
For example, every object has an Object ID, the default is "NA" but certain key objects might have different, unique IDs to allow for more in-depth interactions between triggers and colliders.  
An example of this is the slider mentioned before, it has a unique ID that matches the ID of the trigger it is supposed to activate, when these two entities collide, the trigger will check for a match and if it finds one, will then proceed to execute code (ex: open a door).

<img src="https://cdn.discordapp.com/attachments/727625891076898826/735925684274462821/ezgif.com-optimize.gif" width="720"> 

Interactables that are not meant to represent physics objects (such as a ball or crate) but instead meant to be items such as buttons or sliders are generally referred to as "Static Interactables" even though they all feature physics.
# Technical Design Document - User Experience
Besides a few exceptions, such as the dialogue trees, the game features no on-screen UI whatsoever.  
This is because the need for information is already fulfilled by character dialogue and the player can always guess what is going on by looking at the environment. (Special items and special locations will always look distinct).

<img src="https://cdn.discordapp.com/attachments/727625891076898826/733792234067066981/delete.png" width="420">   

Menus, besides those so-kindly provided (and forced upon us) by SteamVR, will utilize world elements to be interacted with.  
The menu "screen", or level, is a perfect example of this, all the options require the player to push down an actual button.  

# Technical Design Document - Testing Plan 
Besides in-house testing done by myself and my dad, public builds will be handed out to volunteers across several platforms in order to ensure a vast supply of feedback.  

There is no set schedule for tests, it will be whenever a major feature has been added or a deadline is either soon or has already past.  
All feedback will be received directly through Discord instead of a form, this allows me to dissect and better understand the complaints and suggestions of testers through talking to them.  

# Technical Design Document - Technical Risks
As it stands, there is only one technical risk in the project and that is the base of the project itself, VRTK.  
When I started this game, I had the choice between VRTK 3 and VRTK 4.  
In the end, I chose version four because they provided support for it, unlike previous versions.  

There are two big issues with VRTK 4 however, the first one is that there is no documentation, just a bunch of videos on how to set up the basics.  
This is not so bad thanks to the live support they provide, I usually manage to understand a new system by the end of the day.  

That said, the other big issue has been a pain in my back since the start of the project, it is still in development.  
VRTK 4 breaks down, a lot, currently nearly all bugs can be attributed to VRTK in some way or another. These bugs are very hard to fix because of how incredibly complex the code itself is and how little I know its inner-workings, because of this, the overwhelming majority of bug fixing related to VRTK is delegated to the VRTK development team itself (which means that at least updates won't re-introduce the bug), but they can be slow, sometimes they can take upwards of a month and a half.