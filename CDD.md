# Concept (Design) Document 🧪
Project Concrete is a Puzzle-Platformer game. In VR (AKA First Person), scale is relative to the player's actual height.  

## High Concept  
This is a first-person VR game where the player, a mere conscript turned bionic supersoldier after an accident, must use his using his newfound abilities to puzzle a way out of military re-conscription and escape a high-tech medical research institute operated by an evil AI.

## Controls
The player controls the game with two separate systems:  

The first one is the controller itself, you rub your finger on the Vive's pad to move around the scene, it uses slide movement.  
It is an adaptation of standard FPS movement translated into a VR environment.  
<img src="https://cdn.discordapp.com/attachments/716792975228665868/728728332857901168/ezgifcom-gif-maker.gif" width="420">  
(_**Note:** Video from 03/07/2020, may not reflect the current state of polish_) 

<img src="https://cdn.discordapp.com/attachments/727625891076898826/733754859307925596/delete.png" width="720">  

The second one is the player's voice, the game uses voice recognition which allows the player to invoke abilities (superpowers) by saying their name, this is a solution to the lack of buttons on the Vive controller and the awkwardness of floating UI. it is far more immersive too.

## Basic Feature Descriptions
### Movement & Manipulation  
The player will be able to walk around with slide movement and manipulate physics objects with his hands.

The player rubs the Vive's pad to move the character in that direction, the speed is based on the combined longitude from the centre of the pad to the position of the finger and the amount of pressure applied on the pad.  
You can also pick up objects with the trigger button or hold the grip button to push objects, by making these actions be separate states, we slove the very common issue of players misjudging force due to a lack of friction and pushing an object over when they meant to gently pick it up.

## Exotic Feature Descriptions
### Voice Recognition  
This allows the player to activate his abilities (superpowers) without the need to fiddle with the controller itself.  
All the player needs to do is to speak out the name of the ability and it will take effect.  

It also creates a new, more immersive way to interact with characters, being able to almost directly talk to them.  
The player will have a dialogue menu just like most RPG games, but instead of clicking on an option, a word will be highlighted for each option, the player can speak that word and the game will automatically select that as the chosen answer.  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733777655786373180/delete.png" width="420">   
<sub>The image above shows a photoshopped version of Fallout 3, the "keyword" for each dialogue option is glowing yellow.</sub>

Though this description is simple, this is how the system works, you just call out either an ability or a dialogue option and the game will then automatically process it and react accordingly.  

## Level Sample & Philosophy Dissection  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/727996031622447265/BCE1.png" width="420">  

The game's level design philosophy is to divide the game in two sections: The teaching part and the challenge part.  
The player will spend the first half of the game in a "safe" environment where he can freely test and learn the game's mechanics and also become accustomed to the control scheme and other nausea-inducing effects of VR.  
In the level provided above, the player is taught how to interact with physics objects, doors and how to use voice commands, there are no threats in the level itself, though there are some small puzzles along the way.  

The other half of the game will be spent challenging the player which now has a strong grasp of his own capabilities, there won't be any bad guys with guns running at him, it will be puzzle and platforming challenges, dodging lasers while in a spinning platform kind of stuff.  
_Its sci-fi Takeshi's castle / Wipeout._  

There are in-depth level breakdowns at the TDD, [click this link right here](https://github.com/HugoCortell/Project-Concrete-WIKI/wiki/TDD#technical-design-document---level-breakdown) to view it.  

## UI design and execution
UI does not generally work well with VR titles, as such most of the UI will be shown as in-world objects.  
For example, tutorial tips will be videos being played on flatscreen TVs, this follows the artistic theme too.  
The game's menu will be a black room with a single light pointing to a button that says "Start".  
<img src="https://cdn.discordapp.com/attachments/727625891076898826/733792234067066981/delete.png" width="420">   
<sub>This screenshot shows the menu room, with notes showcasing what each placeholder item is supposed to be.</sub>

Though that is not to say that the game will not include on-screen UI, some large items (for example: gas mask overlays, not that there will be any) will render on-screen but will follow the player's head momentum to ensure it does not feel out of place.  
<img src="https://miro.medium.com/max/848/0*0J-VNVRJKEGMFsdv" width="420">  
<sub>The reference image above shows the UI from Metroid Prime, it jitters with movement.</sub>  

The best example of this is the way the UI jitters with momentum when the player moves on Metroid Prime. 

## Artificial Intelligence (Character Behaviour Programming)
The game will have no AI-driven NPCs (though a character is themed as an AI), it is designed deliberately so that the player never once physically encounters another character. Those characters that the player does meet are all either obscured or not visible whatsoever.  

This is done for two reasons, the first one is to save time but most importantly it is done to create an eerie setting for the player to ponder about. The same way that Darksouls or Lovecraftian horror thrives in the questions it does not answer, this feeds into it all the same.  
A big part of the story is trying to understand why the player is trying to ditch draft, not knowing why you are fighting or even who you are fighting for is a powerful way of expanding the value of the story without extra development cost.  

## Market Analysis  
### Target Audience  
The main target audience will be game developers looking to hire people.  
The game is designed to pique people's interest and to provide a form of proof of my ability.  

A secondary audience would be gamers which would rather watch games than play them, VR games are often better watched than played.  
People will sit through a 40-minute update video for H3VR.  
This still filters through to the first audience because its good PR.  

### Competitors  
This game does not compete on the open market.  
In terms of similar games, Pavlov VR is probably the closest given that there are not many (popular) VR platformer games that are designed so similarly to non-vr games. But in order to have the game become a platformer, you must modify it yourself, which invalidates any direct comparison.

### Contact Information  
gd58hugo@vfs.com - Commander-in-Chief of Southern European Design Division and Head Honcho at Béton volonté LLC.  