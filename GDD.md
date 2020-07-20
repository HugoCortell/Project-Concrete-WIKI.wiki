# Game Design Document 📝 
When I made the CDD, I made it knowing it was a concept document, something I could theorise and make radical, far-fetched assumption with.  
Here, I wish to work with proven ideas. While fantasising is all well and good, it means that what's written will either need to be scrapped or entirely re-written as soon as I am faced with the realities of testing. This is a massive, unnecessary time sink.

This document will only include things that I can either prove or have high confidence that it can be done.  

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
## Top 5 Features  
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
Players will be able to use their voice in order to activate abilities and even talk to other characters, this helps alleviate the issue caused by the lack of buttons and methods of interaction presented by the HTC Vive's controller and proves a more seamless experience.  
### Ability Utilization  
Blah blah solve stuff in creative ways thing
See a more in-depth breakdown at the Ability Specifications section.  

# Game Design Document - Features - Ability Specifications 
This section follows a template, which demands things that might not be necessary in every case, such as a visualization or metrics.  
## Template (removed when all abilities are completed)
Description  
### Visualization
<img src="" width="420"> 

Description of image contents.  
### Metrics
| Item | Value|
| ------ | ------ |
| XXX| XXX|

## Highlight
Makes important items or objects glow for a short period of time, useful for finding vital progression items or secret pathways.
### Visualization
<img src="https://cdn.discordapp.com/attachments/727625891076898826/727625922408218644/Basic.jpg" width="420">

The ability is able to change the shader (material) of pre-selected objects when activated.  
### Metrics
| Item | Value|
| ------ | ------ |
| Duration (Seconds)| 10|
| Highlight Colour| Red|

## Freeze
Allows you to disable/enable the gravity of any object you touch.
### Visualization
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733393809857052713/Untitled_Diagram.jpg" width="420">

When the player grabs the object, he is able to activate the ability which will, in turn, disable the gravity of the grabbed object.   
### Metrics
| Item | Value|
| ------ | ------ |
| Gravity| No|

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
Fascism bad kids.