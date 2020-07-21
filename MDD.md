# Media Design Document 🎨  
Project Concrete, by Team Beton (Béton volonté).  
Composed by Hugo Cortell, Hugo Cortell & Hugo Cortell.  

## High Concept
### Camera
First Person, VR.

### Genre
**Definition:**  
Puzzle Platformer

**Inspiration Sources:**  
[Watching Paint Dry: The Game](https://www.moddb.com/mods/watching-paint-dry-the-game) - Story direction  
[Source Engine](https://developer.valvesoftware.com/wiki/Source) - Physics Interactions and puzzle-solving design  
[Pavlov VR](https://store.steampowered.com/app/555160/Pavlov_VR/) - VR movement scheme  

### High Concept Paragraph
This is a first-person VR game where the player, a mere conscript turned bionic supersoldier after an accident, must puzzle his way out of military re-conscription and escape a high-tech research institute operated by an evil AI.

### Gameplay Mockup
![](https://cdn.discordapp.com/attachments/727625891076898826/730124421699862549/delete.png)
In the image above you can see a very simple puzzle, the room has an exit that is blocked by a deadly laser, the player must use his hands to grab and push both cubes in order to block the laser and be granted safe passage.

## Relevant Characters
### Character Name
“He”, “Him”, The character is never referred to by name for plot reasons, he's just some conscript, nobody cares about his name.  
His motivation is trying to ditch military draft so he does not die.  
### Mood Board
<img src="https://storage.googleapis.com/spikeybits-staging-bucket/2017/09/imperial-guard-hor-wal.jpeg" width="420">
<img src="https://miro.medium.com/max/2400/0*oGIebVgYshLsiCGx.jpg" width="420">

The player is portrayed as one amongst thousands, drafted into a war against an unknown enemy so dreadfully strong which makes sane men go mad.  
The player has no choice but to escape the grasp of the authoritarian regime or face his certain doom. Avoid re-conscription at all costs.    

### Character 3/4
<img src="https://cdn.discordapp.com/attachments/727625891076898826/729147843373432832/unknown.png" width="256">

The main character has no physical body (Not a mesh at least). He's just a pair of floating hands.  
The height of the player will vary depending on the user's actual height, for this document a height of 180cm (5'9 feet) will be assumed.

<img src="https://cdn.discordapp.com/attachments/727625891076898826/729148659798900787/unknown.png" width="256">

The only rig necessary is for the hands, it has more bones than usual because of the importance of the hands.

### Character Name
"The AI" is the artificial intelligence in charge of managing part the Biomedical Research Institute, it is a very friendly, professional and accomodating host (its a machine after all) as long as you do not act against its will or that of its masters, its motivation is to its job, its raison d'être.
### Mood Board
<img src="https://i1.theportalwiki.net/img/thumb/7/79/GLaDOS_P2.png/400px-GLaDOS_P2.png" width="256">
<img src="https://images-na.ssl-images-amazon.com/images/I/51K7nuL24hL.jpg" width="256">  

Machines are as close to perfect as possible, they are driven by information and only have the biases that you program in.  
In the case of "The AI", its been programmed by an evil fascist authoritarian state, it has you under watch.

### Character 3/4
"The AI" is never shown, you only hear it through an intercom system that runs throughout the entire facility. 
Its voice will be based on a combination of "The Announcer" from the portal series and "HAL-9000".
### Character Name
**EDIT!!! This character is now no longer canon or wahtever, im replacing him with another, more reasonable, and even cheaper to produce character.**

Yet another nameless character, referred to as "GOD" in the game files, is exactly what it sounds like, he will appear before you when you first "win" the game, telling you about your death and encouraging you to reboot the last level and find a secret path that will lead you to the second half of the game were you try to escape.  
He has no apparent reason to do so, he just feels pitty.  
### Mood Board
<img src="https://techcrunch.com/wp-content/uploads/2010/03/breen.jpg" width="420">
<img src="https://cdn.discordapp.com/attachments/727625891076898826/729155630522171442/delete.png" width="420">  

I had another imagine on mind but was unable to find it.  
God is meant to be portrayed as some sort of agent, like he belongs to a much bigger organization somehow pulling the strings of fate.  

### Character 3/4
<img src="https://cdn.discordapp.com/attachments/727625891076898826/730108918734520421/delete.png" width="420">  

God is about 190cm tall, wears an old-style khaki suit that time has turned brown, and has a well-trimmed and maintained white beard.   
Brown and white are the predominant colours, but he is always shown in a pitch-dark, hard to see-in environment.  

There will be no rigging for this character, thanks to the darkness in the room and the fact that the player will be locked in position, I will probably be able to get away with making him a bunch of animated sprites that slightly vibrate to emulate motion.  

## Environments
### Decription
All environments will be based off brutalism, a style often attributed to both authoritarian regimes and progressive ideals such as egalitarianism.  
Brutalism is not just chosen because of its depressive yet breathtaking architecture, it is also chosen because of how cheap and easy it is to produce levels in the style.

On top of that, this is a very deliberate choice for the platform, slide movement can make people very sick and disoriented if handled poorly.  
While I pride myself in having a solid implementation of the system, it does not hurt to ensure that the level design makes it easy to understand continuity between spaces and be able to retain a sense of position within the world map.  
Large, open (in terms of visibility, they are enclosed otherwise) spaces make it easy for players to utilize reference points to locate themselves.

A very important thing to note too is that most detail will be presented in the form of texture normals, for performance reason polycounts will be fairly low while texture details will be the opposite... PBR.    
### Mood Boards
![](https://cdn.discordapp.com/attachments/727625891076898826/727736522165452804/delete1.jpg)
### Hero Props
<img src="https://cdn.discordapp.com/attachments/727625891076898826/730133828181557258/delete.png" width="420">

First thing to note is that all props will be part of the level geometry, meaning that they will be made using a CSG instead of being a true 3D model.  

This hero prop is a statue of a generic authoritarian strong man, to reflect a sense of strength, the statue is massive in comparison with the player (using GOD for scale), this sense of scale will feel even greater when starting from the bottom up with a VR headset.  
Like most statues, it will be primarily made out of either concrete, metal, bricks or a combination of all; this palette of brown and shades of grey also help convey a sense of darkness. The lack of vivid colours reinforces the fact that this is not a nice place to exist in.  

## Fonts
### **Primary Font:** M+ OUTLINE FONTS, Cōji Morishita
Simple, elegant and flexible.  
This font has everything I could possibly want and more, without the shadow of a doubt this is the font I will primarily utilize.

Look at the site that hosts the font, its the very definition of art: http://mplus-fonts.osdn.jp/about-en.html  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/731688220366209085/unknown.png" width="420">  

_Licence: SIL Open Font License 1.1 (OFL)_

### **Secondary Font:** HK Grotesk, Alfredo Marco Pradil.  
Simple, strong and striking.  
This font will server for a perfect highlight/titular font for my primary font.  

<img src="https://cdn.discordapp.com/attachments/727625891076898826/731688658872303686/unknown.png" width="420">  

_Licence: SIL Open Font License (OFL)_

## Logos
### Project Logo
<img src="https://cdn.discordapp.com/attachments/727625190175015044/731669867190812752/Splash.png" width="420">

### Team Logo
Not the most subtle team logo, being a literal heart of brutalist concrete,  
but I think it looks quite good, it certainly took a lot of effort (one and a half hours to make).

<img src="https://cdn.discordapp.com/attachments/727625891076898826/731711759324282991/BV_TEAMLOGO.png" width="420">