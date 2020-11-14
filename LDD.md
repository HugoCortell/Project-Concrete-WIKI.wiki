# Level Design Document 🧱
The usage of CSGs means that level design is a very step-by-step process where you constnatly tweak, change and tune the map until it "feels right".  
This means a lot of the images (and a few descriptions) might be wildly out of date. It still provides a valid point of reference and is even useful for providing a comparison between the (clearly crapper) original idea and the (better, further developed) results.

This is also why I changed from proper level design blueprints to plain sketches, there is no point to creating such a meassured and well detailed plans if im going to make such heavy changes in response to gameplay influences.

## Index
* [Details and Information](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/LDD#details)

* [Intro Section](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/LDD#intro-scenes)
* [Biomedical Centre Entrance](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/LDD#biomedical-centre-entrance-biomedical-research-institute)

## Details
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

### BCE4
This level has the player interact with The AI for the first time, teaching him about voice dialogue. Dialogue gives lore and tips.  
The AI then challenges the player to pass the following tests:
1. Very hard timing-based bridge skipping.  
2. Doom-style keycard maze with rotating lasers and crushers.  

Upon completion, the player is taken to the elevator hall where he may proceed to the next level.  
<img src="https://cdn.discordapp.com/attachments/716792975228665868/758792137458057276/map_35x82.png" width="420">  

### BCE5
This level does not have many puzzles, instead it is a story turning point which involves a lot of vent crawling through enviroments as the theme changes from simplistic research chambers to complex and vibrant industrial enviroments.  
This level takes place in a disorganized train station.

The original layout plan for BCE5 has been lost. Its somewhere in my PC but I cant find it.

### BCE6
This level takes the player through a storage depo, the first puzzle involves using planks from an elevator to hop across shelves.  
Then the player is given the ability to turbo "boost" (jump), this is used to hop across containers.  
<img src="https://cdn.discordapp.com/attachments/716792975228665868/767111704428544030/delete.png" width="720">  

### BCE7
This level has the player hop across extreme heights and strange angles formed by piles of containers. The goal is to reach the control room to turn on some cranes which will act as impromptu platforms.  
Afterwards, the player must retrieve a data key (name pending) which leads to an ambush by the AI, the player can breakthrough with "boost" and then escape towards the elevator.  
<img src="https://cdn.discordapp.com/attachments/716792975228665868/767111794745016341/delete.png" width="420">  

### BCE8
Level 8 is the munitions distribution centre, which is equipped with turrets for defense.  
The player must avoid the turrets by utilizing cover when possible and "boost" when not.

After the introduction of turrets comes the final ability, "shield". It blocks bullets and must be used in quick succession to cross an open field in the last cargo bay before exiting the level.

### BCE9
This level is the grand finale, a great set-piece stands at its centre.  
A railway meant to vaporize fortifications from great distances, so great that its barrel can fit the size of the player.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/773051235452452915/delete.png" width="420">
<img src="https://cdn.discordapp.com/attachments/727625891076898826/774904378712522783/delete.png" width="420">  
This fact is used to the player's advantage, whose objective is now to cycle the gun and raise its barrel so it may be used as a ramp to access the final level.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/773367957194801152/ezgif-6-c2a67f900627.gif" width="420">  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/773053814684516412/delete.png" width="420">  
The Control room itself does not have much, just a more complicated version of the control room from level 7.  
However, doing so will require the player to navigate through a maze of discarded shells and munitions (which are much larger than the player) while evading multiple moving turrets in order to open the blast door that blocks the way to the control room.
<img src="https://cdn.discordapp.com/attachments/727625891076898826/773050912188268564/delete.png" width="720"> 
### BCE10
This level is the end, the player just talks to The AI and leaves.  
Not the greatest ending. Usually, there's a "but" after this, not here. Not with the time I had left.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/777029120881328148/delete.png" width="420">   
The player starts inside a vent and crawls out into an "overseeing" room, attentative players will remember that The AI is being forced to work for the federation, this room reinforces that.  
Once inside, the player can freely access the "core room" where the central mainframe of The AI lays. To finish the level, the player must disable the "Overwatch Unit" attached to the mainframe by throwing a EMP-grande-like item, upon doing this, The AI will become thankful towards the player and open the elevator for him.