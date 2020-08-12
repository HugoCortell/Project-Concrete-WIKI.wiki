# Game Design Document 📝 
When I made the CDD, I made it knowing it was a concept document, something I could theorise and make radical, far-fetched assumptions with.  
Here, I wish to work with proven ideas. While fantasising is all well and good, it means that what's written will either need to be scrapped or entirely re-written as soon as I am faced with the realities of testing. This is a massive, unnecessary time sink.

This document will only include things that I can either prove or have high confidence that it can be done.  

## Index
_**Note:** This GDD does not include things such as level design or art direction, visit the respective pages for that._  
There is a tab to the right which contains a list of all pages, otherwise [visit the index](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki) for a list of all relevant pages.  

### General
* [High Concept & Vision Statement](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#high-concept)
* [Pillars of Identity](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#pillars-of-identity--personality)
* [Features](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#pillars-of-identity--personality)
* * [Core Features](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#core-features)
* * * [Ability Specifications](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#top-5-features)
* [MOVED: Narrative](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/NDS)
* [MOVED: Level Design](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/LDD)

### Player-Specific
* [Controll Scheme](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#movement-controlls)
* [MOVED: Character Backstory](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/NDS#backstory--characteristics)

## High Concept  
This is a first-person VR game where the player, a mere conscript which has been given bionic parts after an accident, must use his using his newfound abilities to puzzle a way out of military re-conscription and escape a medical research institute operated by a fascist AI.

## Vision Statement  
The goal of Project Concrete is to create an awe-inspiring world to go alongside the well-thought-out control scheme that will lead to an environment where immersion is maximized and used to great effect in order enhance the puzzle-solving gameplay of the game.

## Pillars of Identity & Personality  
These pillars help answer questions and establish guidelines about how to handle thematic implementations.
### The many work for the few
In this world, those few who hold power oppress the many that don't and uses them as a cheap, disposable workforce, all whilst portraying themselves as the good guys. The world is unified under oppression and violence.  
### Every building is a castle
Tall ceilings, open spaces, thick walls.  
Everything about the architecture must radiate an imposing feeling of strength, almost as if they built it to become an impromptu bunker when needed.
### The player is a small part of the puzzle
The narrative may be built around the player, but much of the greater story does not involve the player in any way, this is a whole world, you are just experiencing a small piece of it from the perspective of a single individual. 
He is not a hero that saves people, his only goal is to live. 

# Game Design Document - Features
## Core Features  
### Movement Controlls  
The player traverses the game's levels using slide controls, this is more immersive and fairer on the level design than the standard teleport system seen in nearly all other VR titles.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733754859307925596/delete.png" width="720">

<sub>The image above shows the current control scheme, it is a standard HTC Vive controller.</sub>

The player lays his fingers on the pad in order to direct the movement.  
Speed and direction are based on a combination of length from the centre point and pressure applied to the pad.  
If the player applies sufficient force to the pad, the state will change from "walking" to "running", this will increase the maximum speed assigned to the length of the pad.
| Movement Type| (Maximun) Units Per Second|
| ------ | ------ |
| Walking| 1.5|
| Sprinting| 3|

| Deadzone| Value|
| ------ | ------ |
| Inner-Ring| 25u|
| Outer-Ring| 25u|

The player is also capable of interacting with the environment by picking up (trigger) or pushing (grip) objects.

<img src="https://cdn.discordapp.com/attachments/727625891076898826/741388619880857742/ezgif.com-gif-maker1.webp" width="720">

<sub>The image above shows hands opening and closing based on the force applied to the trigger.</sub>

Under normal circumstances, the player's hands can go through objects, this is done to ease the process of picking up objects and to ensure objects are not knocked down by mistake. Picking up objects requires the player to be in contact with said object, then upon pickup, it will follow the player's hand. Some objects might require more momentum to lift and transport due to heavier emulated weight.  

The player is also able to push objects with his hands, pushing will enable the hand's collision boxes.  

All buttons work independently of each other unless stated otherwise, this means that multiple button inputs can be used at the same time.  

### Voice Recognition  
Players will be able to use their voice in order to activate abilities and even talk to other characters, this helps alleviate the issue caused by the lack of buttons/methods of interaction presented by the HTC Vive's controller and proves a more seamless experience.  

Throughout normal gameplay, the player will be able to activate his unlocked abilities by speaking out their name.  
At specific points the player will be presented with a dialogue tree which he can interact with and select an option by speaking out the singular keyword that each dialogue option has, the keyword will be presented in glowing yellow whilst the rest of the text will be a different colour.  
_Nothing will happen if a keyword is not recognized._  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/740335202634825778/unknown.png" width="420">

<sub>The image above shows cardboard Hugo, he will react to said keywords plus physical contact.</sub>

View more details [at the TTD](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#speech-specific-interaction).

### Physics Interactables
The game features a physics interactables system, certain objects (all of which have physics to some degree, even if kinematic/restricted) will be able to be picked up and manipulated by the player. Physics interactions are a very big part of VR experiences, but it is also a really complicated thing to implement and fine-tune, as such, this game aspires to emulate the quality of better titles but with the polish that is expected of a one-man army with no programming background.

Physics Interactables are anything that the player can physically interact with, from buttons and levers to boxes and balls.  
It is core to the game that the player enjoys the experience of playing with physics objects, they are used in several ways for puzzles (such as keys or buttons) but it should also be fun to mess with prop objects for the sake of it.

Given the high-technical nature of Physics Interactables, please [click here](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#physics-interactables) to view this section on the TDD.  
The TDD section includes things such as how weight is emulated, procedures and utilization for "static interactables".

# Game Design Document - Features - Ability Specifications 
_**NOTE:** Not every ability has metrics that can be tweaked, if an ability proves to not work out, it will just be cut._
## Freeze
Allows you to inverse the gravity of any object you touch.  

This ability serves two purposes, the first one is to allow the player to launch objects at a greater distance. This is useful for puzzles that require you to place objects in a given spot that would usually be inaccessible through normal means.  
The second is to allow the player to move heavy objects with greater ease, heavy objects can at times seem immovable, by removing their gravity they become a lot easier to pick up and transport.

<img src="https://cdn.discordapp.com/attachments/727625891076898826/733393809857052713/Untitled_Diagram.jpg" width="420">

When the player grabs an object, he is able to activate this ability which will, in turn, enable or disable the gravity state of said object depending on its previous state.   