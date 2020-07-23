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
* [Narrative & Characters](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/GDD#top-5-features)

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
### In the future, we still use CRTs
The so-called "Human Federation" has been in a slow, painful economic and technological decline for decades due to the expenses of war.  
The player may be in a facility meant to show the most cutting edge of technology, but it seems like the cut corners there too...  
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
## Core Features  
### Movement Controlls  
The player traverses the game's levels using slide controls, this is more immersive and fairer on the level design than the standard teleport system seen in nearly all other VR titles.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733754859307925596/delete.png" width="720"> 

| Movement Type| Units Per Second|
| ------ | ------ |
| Walking| 1.5|
| Sprinting| 3|

| Deadzone| Value|
| ------ | ------ |
| Inner-Ring| 25%|
| Outer-Ring| 25%|

### Voice Recognition  
Players will be able to use their voice in order to activate abilities and even talk to other characters, this helps alleviate the issue caused by the lack of buttons/methods of interaction presented by the HTC Vive's controller and proves a more seamless experience.  

Throughout normal gameplay, the player will be able to activate his unlocked abilities by speaking out their name.  
At specific points the player will be presented with a dialogue tree which he can interact with and select an option by speaking out the singular keyword that each dialogue option has, the keyword will be presented in glowing yellow whilst the rest of the text will be a different colour. 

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

# Game Design Document - Narrative & Characters
## Main Character Backstory & Characteristics  
The main character has been explicitly left disabled by the realities of war.  
Because this is a sci-fi story, a disabled character is not someone who is to be pitied, but instead empowered by the fortunes of technology.  
This is the in-game explanation for why the player has soo many far-fetched special abilities.  

Although the player is fortunate enough to not be in a permanently crippled state, he was given this technology (against his will) because he is a conscript belonging to an authoritarian regime. He is now a tool for warfare and will be re-conscripted and sent back to the front as soon as he is deemed ready for combat. Thankfully, all soldiers that return from the front have their memories wiped so they don't speak of the state of the war or the things they may have seen or done in the process.  
The player will need to go through training all over again before he is shipped out to the front, this is the only opportunity he will get to escape and flee from conscription...

Though this backstory establishes that the player is stronger and more capable than your every man, he is, as much as everyone else, at the mercy of the ruling class. He will live or die at the whim of the people in charge.  
Whether this is a story of an exemplary man cutting down the chains of oppression that hold him down, or the story of a measly man simply wishing to live another day is up for interpretation.

## World Themes & Backstory  
The world is, by design, shrouded in a void of mystery.  
It makes itself feel bigger than it actually is in reality and makes you ask questions that it does not actually have answers to.

In an alternate future, all of humanity is united under "The Human Federation".  
Federation only in name, the reality is that the world has fallen to fascism, a one-party state rules with a ruthless iron fist and anyone who opposes them is disposed of without anyone batting an eye.

In this world, a faction of unknowns stand to oppose the Federation, very little is known about them, everyone who returns from the front has their memories wiped so that they may not spread information to the civilian population about the war that they are supposedly winning.  
They might just be a nation which opposes fascism or they might even be aliens. Nobody really knows and nobody wishes to ask.  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/735981003654299708/hcbTFbVP_PjrvcEc3OBtog_r.gif" width="420"> 
<img src="https://cdn.discordapp.com/attachments/727625891076898826/735985006693843024/ezgif.com-gif-maker3.png" width="420"> 

Regardless, it is clear that this war, which has raged on for many years, has devastated the economy of the Federation and lead to much strife.  
In this world, only two jobs exist, you either fight at the front or work back home making weapons. There are not enough living people left to support any other jobs.  
This applies to the research institute that the player will attend, all of its staff was sent to the front as doctors or medical assistants, even if most of them have never practised actual medicine.  

The research institute is commanded by an unlikely individual, a sentient artificial intelligence.  
Though artificial intelligence is achievable in this world, it has been banned by the authorities whom fear that they might feed dangerous ideas to those around them, as such, the artificial intelligence in the research institute was only left intact because of the lack of people to replace it.

On top of that, the few AIs that are allowed to operate have all been given "prime directives" which limit the actions they might take, many of them are allowed to operate in full capacity as long as they are always doing so for the benefit of the Federation.  

Overall, the world is in a deplorable state, the lack of resources has men fighting with bolt action rifles in the era of laser weaponry;
and as mountains of corpses pile up high, the authorities only grow more desperate to do whatever may be necessary for the survival of the state...