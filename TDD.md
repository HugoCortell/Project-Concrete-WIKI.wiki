# Technical Design Document 💾  
## Index
The index contains all the relevant parts of the document in order to allow you access to specific sections with ease.  
Below you will find all the section titulars and any especially important micro-sections within a section.
 
* [Technical Design Document - General](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---general)
* * [Tools - Software (General)](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#tools--software-general)
* * [Milestones](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#milestones)
* * [Design Implementation](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#design-implementation)
* * [Assets List](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#assets-list)
* [Technical Design Document - Programming Conventions](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---programming-conventions)
* [Technical Design Document - Mechanics Breakdown](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---mechanics-breakdown)
* [Technical Design Document - Level Breakdown](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---level-breakdown)
* [Technical Design Document - Testing Plan & Risks](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---testing-plan--risks)
* * [Technical Design Document - Risks](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#risks)

# Technical Design Document - General
This Technical Design Document includes all details necessary to understand a general overview of resource utilization and execution of design ideals listed on the Game Design Document.  
## Light Summary Description
Project Concrete is a first-person (HTC-Vive) VR light-platforming puzzle game.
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
| HOTween V2| [Link](http://dotween.demigiant.com/)| Allows for a superior animation workflow|
| Realtime CSG| [Link](https://realtimecsg.com/index.html)| Primary level design tool|
| LightShafts| [Link](https://github.com/robertcupisz/LightShafts)| Improves visual fidelity of light|
| Amplify Occlusion| [Link](https://assetstore.unity.com/packages/vfx/shaders/fullscreen-camera-effects/amplify-occlusion-56739)| Improves visual fidelity of level intersections|
| ShaderForge| [Link](https://github.com/FreyaHolmer/ShaderForge)| Makes shader creation easier|
| cell | [Link](XXXX)| cell |
## Milestones (TO BE MOVED TO NEW PAGE)  
***NOTE**: Date is listed as DD/MM/YYYY.*  

**Status Breakdown:**  
✔   Completed  
🛠   In-Progress  
🔜   In to-do list  
📆   Unknown (Planned, but not being worked on)  
❌   Failed  

| Milestone| Deadline| Status| Accomplishment Goal|
| ------ | ------ | ------ | ------ |
| Movement Prototype| 21/07/2020| ✔| Creation of basic showcase of movement|
| Interaction Prototype| 21/07/2020| 🛠| Creation of basic physical interactions|
| Voice Command Implementation| 21/07/2020| ✔| Implementation of voice recognition libraries|
| Creation of DEMO scene| 21/07/2020| 🔜| Level to showcase prototype progress|
| cell | UNKNOWN| 📆| cell |
| cell | UNKNOWN| 📆| cell |
| cell | UNKNOWN| 📆| cell |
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
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |

### Assets list 3D
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |

### Assets list Audio & Video
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |

### Prefabs
| Level|  Name| Ammount|
| ------ | ------ | ------ |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |

### Levels
| Section| Ammount|
| ------ | ------ |
| cell | cell |
| cell | cell |
| cell | cell |
| cell | cell |
| cell | cell |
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
```
* The usage of `Update` is to be avoided at all costs, when possible replace it with a self-calling delayed function.
* The usage of `Type.Find` outside of awake is also to be avoided at all costs, unless absolutely necessary for reasons such as automation.
* If a function only leads to one line of code, then it must all be written in one line using lambda.
* Similarly, If an `if` statement leads to only one line of code, then it must all be written in one line.

# Technical Design Document - Mechanics Breakdown  
## VR-Related Interactions  

## Speech-Specific Interaction  

## Abilities  
Abilities are the player's superpowers, they are presented as [Word here for the field of medicine of peg legs] enhancements.
### Highlight Vision  
The highlight vision allows the player to highlight important objects within his field of view.  

The game manager will upon loading a new level find and clear the player's "important" object array, then it will find an object named "Local Database" which stores that level's level-specific references (they are assigned in-editor) and have the player copy its "important" object array over.  
Once this is done, the player will be able to activate this ability, which upon activation will get every object in the array using `foreach` and apply a shader which makes it glow red. This can be toggled using a simple boolean.  

![](https://cdn.discordapp.com/attachments/727625891076898826/727625923423109190/TDDexp.jpg)

### Freeze  
Freeze is really straightforward and simple, requiring less than 20 lines of (new) code in total. There won't be a diagram for this one.

Using events, the game will store in a list every game object that is currently being picked up by the player.  
If the player uses the voice recognition to activate the ability, it will run a `foreach` item in the list and disable/enable its rigid body gravity.  

# Technical Design Document - Level Breakdown  
### Legend
* The contrast between white and blue is used to indicate differences in height.
* Doors are indicated as nudges on the walls.
* Doors that are orange represent windows.
* Walls/Lasers with holes in their outline smaller than 1u symbolize that there is space under it.
* Objects with holes in their outline smaller than 1u symbolize that they are on a lower level/floor.
* Red 0.5u lines are lasers.
* Physics Props that are relevant to the puzzle will be shown as orange blocks.
### Annotations
* The player is equal to one unit.
* The height of walls will be decided upon during production but can be estimated by looking at the number of levels within one room.
* Unless stated otherwise, non-essential objects will not be shown on the schematics.
## Intro Scenes
### Menu Level
The game's menu is an actual level, this is because staring at floating text is not immersive.  

The way the level is set up is quite simple, the player appears in a dark room where there are a few TV's explaining the bare basics of movement and interaction with buttons. A voice will help the player along if he takes too long to figure it out.  

The player will inevitably cross the dark room in order to press the big, bright, red button.  
This will fade the screen out and play an audio cue letting the player know who he is and what is is doing before loading the next level.  
The audio will be of a doctor and a nurse debating if he is ready to be sent to the BRI, after all, he only lost the majority of its body parts and functions a short while ago!  

On a similar topic, the game does not feature a pause menu because SteamVR already provides one. Its better than anything I could make for sure.
### Tram Ride
## Biomedical Centre Entrance (Biomedical Research Institute)
### BCE1
This is the testing subject arrivals station of the biomedical research institute.  
The player is allowed out of the tram through automatic doors and is guided to a corridor, the player will be properly introduced to movement here.

Once inside the first test chamber, the player will be introduced to physics interactions, having to push over some boxes before going up some stairs to the next chamber.  
The second chamber is full of small items, one of them is a key to a door in a previous corridor door which is required to proceed; This key can be found by using the player's first ability, "Highlight".  
Once the player has found and placed the key near the door's scanner, he can proceed to the elevator that will take him to the next tests.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/730163871981240500/BCE1.png" width="420">  

### BCE2
The elevator leads to a large, hopen room with a statue at the centre of it;  
The player is instructed to approach the statue if he wishes to know more about it, here he will be introduced to the utilization of voice recognition for actual interaction with characters.

Above the main room are two bridges that can be accessed via some stairs at each side of the room, these bridges, however, are blocked with lasers, the player will have to push large objects (crates) to block the lasers in order to proceed to the next elevator unharmed.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/730162213243060294/BCE2.png" width="420">  

### BCE3
This level starts with one large room that leads to a set of stairs, there is a one-way door (this room being in the out direction) to the side.  
Once the player takes the stairs, he will have to cross a short bridge (~0.5 - 0.15u), if the player falls to the lower level in this platform or any after it, he will have an exit that will lead him back out into the start.  

The second platform is far more complex, the player is tasked to use his newly gained "freeze" ability to shoot small boxes into a target, once the player hits the target, a bridge (marked as the green stairs) will appear and allow the player through.  

The final platform is the exact same challenge except that now the distance is much shorter but also there is an "anti-gravitational field" which will re-enable the gravity of any object that passes through it. The player can solve this task by either using a normal throw to toss an object or if he is creative enough, go to the lower level and freeze the object at an angle where the laser won't hit it.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/730997197180633150/BCE3.png" width="420">  

# Technical Design Document - Testing Plan & Risks  
## Testing Plan
Besides in-house testing done by myself and my dad, public builds will be handed out to volunteers across several platforms in order to ensure a vast supply of feedback.  

There is no set schedule for tests, it will be whenever a major feature has been added or a deadline is either soon or has already past.  
All feedback will be received directly through Discord instead of a form, this allows me to dissect and better understand the complaints and suggestions of testers through talking to them.  

## Risks  
Its a solo game, the entire project is a risk lol (this is a placeholder)