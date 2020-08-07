# Game Design Document 📝 
When I made the CDD, I made it knowing it was a concept document, something I could theorise and make radical, far-fetched assumptions with.  
Here, I wish to work with proven ideas. While fantasising is all well and good, it means that what's written will either need to be scrapped or entirely re-written as soon as I am faced with the realities of testing. This is a massive, unnecessary time sink.

This document will only include things that I can either prove or have high confidence that it can be done.  

## Index
_**Note:** This GDD does not include things such as level design or art direction, visit the respective pages for that._

### General
* [High Concept & Vision Statement](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#high-concept)
* [Pillars (Multiple)](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#pillars-of-identity--personality)
* [Features](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#pillars-of-identity--personality)
* * [Core Features](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#core-features)
* * * [Ability Specifications](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#top-5-features)
* [MOVED: Narrative](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/NDS)

### Player-Specific
* [Controll Scheme](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#movement-controlls)
* [Character Backstory](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#main-character-backstory--characteristics)

## High Concept  
This is a first-person VR game where the player, a mere conscript turned bionic supersoldier after an accident, must use his using his newfound abilities to puzzle a way out of military re-conscription and escape a high-tech medical research institute operated by an evil AI.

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

# Game Design Document - Features
A very important thing to note is that a lot of "basics" (such as climbing) are covered by the "VRTK" section on the TDD, the reason why it's not shown on the GDD is because I cannot tweak or modify such content, doing so would cause issues with dependencies.  
Essentially, the mechanics below are things I have designed and produced instead of casting them out of a mould.  

The choice of using VRTK is one I do not regret, even with all the bugs and constraints it has caused, it still is what allowed me to create the project in the first place. Even if the tool is not perfect, I could not build without it.

## Core Features  
### Movement Controlls  
The player traverses the game's levels using slide controls, this is more immersive and fairer on the level design than the standard teleport system seen in nearly all other VR titles.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733754859307925596/delete.png" width="720"> 

The player lays his fingers on the pad in order to direct the movement. 
Speed and direction are based on a combination of length from the centre point and pressure applied to the pad.  
The player is also capable of interacting with the environment by picking up (trigger) or pushing (grip) objects.

<img src="https://cdn.discordapp.com/attachments/727625891076898826/741388619880857742/ezgif.com-gif-maker1.webp" width="720"> 

| Movement Type| Units Per Second|
| ------ | ------ |
| Walking| 1.5|
| Sprinting| 3|

| Deadzone| Value|
| ------ | ------ |
| Inner-Ring| 25u|
| Outer-Ring| 25u|

### Voice Recognition  
Players will be able to use their voice in order to activate abilities and even talk to other characters, this helps alleviate the issue caused by the lack of buttons/methods of interaction presented by the HTC Vive's controller and proves a more seamless experience.  

Throughout normal gameplay, the player will be able to activate his unlocked abilities by speaking out their name.  
At specific points the player will be presented with a dialogue tree which he can interact with and select an option by speaking out the singular keyword that each dialogue option has, the keyword will be presented in glowing yellow whilst the rest of the text will be a different colour.  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/740335202634825778/unknown.png" width="420"> 

View more details [at the TTD](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#speech-specific-interaction).

### Physics Interactables
The game features a physics interactables system, certain objects (all of which have physics to some degree, even if kinematic/restricted) will be able to be picked up and manipulated by the player.  
Physics interactions are a very big part of VR experiences, but it is also a really complicated thing to implement and tune, as such this game aspires to emulate the quality of better titles but with the polish that is expected of a one-man army with no programming background.

Given the high-technical nature of Physics Interactables, please [click here](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#physics-interactables) to view this section on the TDD.  
The TDD section includes things such as how weight is emulated, procedures and utilization for "static interactables".

# Game Design Document - Features - Ability Specifications 
_**NOTE:** Not every ability has metrics that can be tweaked._
## Highlight
Makes important items or objects glow for a short period of time, useful for finding vital progression items or secret pathways.
### Visualization
<img src="https://cdn.discordapp.com/attachments/727625891076898826/727625922408218644/Basic.jpg" width="420">

The ability is able to change the shader (material) of pre-selected objects when activated.  
### Metrics & Variables
| Item | Value|
| ------ | ------ |
| Duration (Seconds)| 10|
| Highlight Colour| Red|

## Freeze
Allows you to disable/enable the gravity of any object you touch.
### Visualization
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733393809857052713/Untitled_Diagram.jpg" width="420">

When the player grabs an object, he is able to activate this ability which will, in turn, invert the gravity state of said object.   