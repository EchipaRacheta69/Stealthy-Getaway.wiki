# High Concept

## Idea

You've completed your mission as a spy and now you have to get out of the jungle. The troops are suspecting you, so your time is limited. Choose between hiding in the bushes or killing the soldiers, jump over trees, find the right path and leave the jungle war as soon as possible. The pilot is waiting for you.

## Description

A 2D platformer with level design similar to Sonic where the player is rushed to find the end of the level as fast as they can. It's a game about searching for the end of the levels, making decisions and fighting when necessary.

## USP

The only platformer that gives the player a sense of urgency and danger at any given time.

# Gameplay

## First minute

When the user first starts the game, he is directly introduced to a tutorial level where he is presented the basic mechanics of the game. The tutorial level is split intro 5 sections.

* First section: The player is taught how to move left and right using A/ D/ Left/ Right keys. After they walk for a few meters in the right direction (the right side of the screen), they enter the second section.
```
   ___
  /0_0\
  \___/
    |         Use WASD/ Arrow keys to move.
 -------
    |
    |
  /   \
 /     \
----------------------------------------------------------
```
* Second section: A tree appears and a key mechanic is introduced. The player is shown a message that forces him to jump on the tree. The player cannot proceed any further until he is in the tree.

```
                   ________
                  /    _   \
                 /  _       \
   ___          |      _     |
  /0_0\          \__      __/      Press W/ Up arrow to climb the tree.
  \___/             \  _ /
    |                ||||
 -------             ||||
    |                ||||
    |                |||| 
  /   \              ||||
 /     \             ||||
----------------------------------------------------------------------------
```

* Third section: An ally soldier appears. The player is taught that allies will start attacking them once they see them. The player is advised to wait for the soldier to go so that he is not noticed. Once the soldier goes away, the player is free to to get out of the tree.

```
                     player
                       |
   soldier             |
     |                 v
     |
     |             ________
     v            /   ___   \
                 /   /0_0\   \
   ___          |    \___/    |
  /0_0\          \__   |   __/      If soldiers see you, they will start attacking you.
  \___/             \-----/            Wait for the soldier to go away.
    |                ||||
 -------             ||||
    |                ||||
    |                |||| 
  /   \              ||||
 /     \             ||||
------------------------------------------------------------------------------------------
```
* Fourth section: The player gets out of the tree and continues moving to the right of the screen. This time, they encounter a soldier, and cannot hide so they're forced to fight with the soldier that is attacking. The player is taught how to fight using the F key. 

```
                
                
   player                            soldier
     |                                 |
     |       use the F key to          |
     |      attack the soldier         |
     v        with a knife             v
                                     
   ___                                ___          
  /0_0\                              /0_0\         
  \___/    /                         \___/         
    |     |                            |           
 -------<o>                         -------        
    |                                  |           
    |                                  |           
  /   \                              /   \         
 /     \                            /     \        
------------------------------------------------
```
* Fifth section: The player encounters a section where the map splits and has a choice about where to go. They encounter a few of these types of sections, and his goal is to find a helicopter. Once the helicopter is found, the introductory level is complete, and the player is taken to the main menu of the game.

```
                                                                helicopter
                                                                    |
                                                                    |
                                                                    v

                                                          ---------------------
                                                                     |
                                                                     |
                                                               ______________         /|
                                                              /   |           \       / |
                                                              |   |           |---------
                                                               \______________|
                                                                  |        |
                                                             --------------------------
                                                            /                          \
                                                           |                            |   <------------- another platform
                                                          /                             |
                                                         -------------------------------|
                                                                    
                                   ___________________
   ___                       _____/                    \
  /0_0\                    /                            ___
  \___/                   _______________________          \
    |                                            \           _____          <------- platform (image that is longer)
 -------                                          -----------
    |            
    |            
  /   \          
 /     \         
-------------------------------------------------------------------------------------------------------------------------------
```

Once the tutorial is complete, the regular UI of the game is presented. If the player doesn't complete the tutorial successfully, the next time they open the game, they will be presented with the tutorial again. This makes sure that the player knows how to play the game when they enter the first level.

## Gameflow

The player is constantly exploring the map to find the helicopter which he uses to escape. They are trying different paths in the hope that he will reach the destination. There is an in-game timer telling the player how much time they have left to find the helicopter. This makes the player rush to find the destination.

As they travel, a mini-map of the level is being uncovered so they know where they've been so that they don't go through the same sections again.

While the player tries to find his way, the main character encounters soldiers that he must either avoid, or fight. If the player chooses to avoid them, they might lose valuable time and lose the game. If they choose to fight them, they might get rid of them quicker, but with the risk associated with dying in the fight.

## Victory and rewards

Once the player finds the helicopter, the level is complete and they receive a number of stars depending on how fast they completed the level relative to the cooldown time of the level.

The stars are used to unlock future levels.

## Mechanics

The main mechanics of the game are:

* Movement - The main character is able to move left/ right, jump and climb down trees.
* Climbing - When the main character encounters a tree, he can climb it. Once he no longer wishes to stay in the tree, he can climb down.
* Attacking - The main character can use a knife to fight soldiers.

## Controls summary

* WASD/ Arrow keys - move
* WS/ Up Down Arrows - climb trees
* F - attack soldiers

# Art

## Look & Feel

The game has a cartoonish stylized art style. The colors are dark and gritty, but character designs are exaggerated and the environments are simplified. The important objects in the scene have bold outlines and bright colors to create a strong visual impact and make the game feel more dynamic and action-packed.

## Graphical Design

Characters use exaggerated designs with larger-than-life proportion. The main character (a spy) has a lean, athletic build with long legs and arms, while the enemies are portrayed as bulky and imposing. 

The environments are stylized, with simplified shapes and forms. There will be multiple types of environments in the game, each with its own unique color palette to create a distinct mood. For example, the levels set in a city environment at night will have a predominantly dark color scheme, with pops of bright neon lights to highlight important objects and areas.

In terms of animations, the movements will be exaggerated  to give the characters a sense of personality and flair. The spy will have acrobatic moves like flips and jumps, while the enemies have slow, lumbering movements that make them seem more menacing.

## FX & Music

There will be some generic FX sounds that are played any time a player does a certain action. For example, the sound of attacking the soldier, or the sound of a soldier attacking the player.

Depending on the environment, there might be different sound effects for the background noise and music, but also for the interactions with the environments. 

For example, the sound of the player moving might sound like stepping on leaves while in a forest. The sound for this action while in a city might sound like stepping on concrete. 

There will be an unique background song for each type of environment. Certain sections of the songs will loop seamlessly. 

## Voice

The soldiers will talk gibberish to give the game a funny and cartoonish vibe. There will also be sounds for when the characters are hurt/ injured. [https://youtu.be/2uhxrPhVO8Y](https://youtu.be/2uhxrPhVO8Y)

## UI

### Main Menu
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/MainMenu.png)

When the player starts the game, they'll be shown a menu with the following buttons:
* Play: transition to the Level Selector menu.
* Options: transition to the Options menu.
* Quit: exit the game.

### Level Selection
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/LevelSelector.png)

The game is divided into multiple stages. Each stage has a unique theme for the levels: jungle, city, and snowy tundra.

For each stage, the menu will contain a roadmap with the levels labeled with their number. Between the levels, it will be drawn a dotted line which represent the current progress of the player.

Above each level, the number of stars obtained will be shown.

To progress to the next stage, the player will need to obtain at least 2 * number_of_levels stars. An arrow button will be unlocked and the player will be able to make the transition to the next stage.

In the upper left corner, the player has the possibility to go back to the main menu, by pressing the back button.

### Game Level
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/Game%20Level.png)

In the upper left corner, the player has the possibility to pause the game by pressing the pause button.

On the right side of the pause button, two bars are displayed, labeled accordingly to the remaining time and health.

In the upper right corner, the player can see a mini-map where he can see the sections of the map that he explored. The unexplored sections of the level will appear black on the mini-map.

### Pause Level
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/Paused.png)

The game will be paused and the player will select one of the options:
* Resume: the game will be resumed.
* Options: transition to the Options menu.
* Quit: transition to the Level Selector menu.

### Victory
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/Victory.png)

Upon completing the level, the player will be given a number of stars depending on how fast he completed the level. The stars will be shown in this menu. A nice animation where the stars appear one after another should be implemented.

The player can select one of the following buttons:
* Next: transition to the next level.
* Replay: the player will restart the current level.
* Quit: transition to the Level Selector menu.

### Lose
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/Ending.png)

When the game timer expires, or the health drops to 0, the Losing Menu appears. It informs the player that he has lost, and offers them the possibility to start the level again and go back to the Level Selector menu.

In this menu, there is a respawn timer, which automatically respawns the player after 3 seconds. We made this choice so that the player is more likely to continue playing after death, instead of rage quitting the game.

This menu contains the following buttons:

* Respawn: restarts the game.
* Quit: transition to the Level Selector.

### Options
![](https://github.com/EchipaRacheta69/Spioancele-Ninja/blob/main/Options.png)

Since the game doesn't rely on advanced rendering techniques, the Options menu is minimal and it only contains 3 sliders which control the volume of the game:

* Master Volume
* SFX Volume
* Music Volume

# Game Design

## Story

The main character is a spy who pretended to fight in a war and now has to go back to his spying agency. For each stage, he must find a helicopter that gets him out of the battlefield. 

When soldiers that were in the same team as him see him, they figure out that he's a spy so they turn against him.

## Level Structure

For each level, there will be multiple paths that the player can take, each with its own challenges and enemies. 

The player must find a helicopter somewhere on the map. They don't know the right path, so they must explore the map in order to find it. To assure that the levels can be replayed, each time the game starts, the helicopter will be placed at the end of random predefined path.

Levels will contain predefined sections where soldiers patrol. Near some of these sections, there will be trees where the main character can hide from the soldiers.

Each level will have a predefined completion time set by the level designer. If the player completes a level successfully, they will be awarded a star. To get get more stars, the following conditions must be met:

* 2 stars: when the level is complete, the remaining time of the level is above 30% of the total time for that level.

* 3 stars: when the level is complete, the remaining time of the level is above 50% of the total time for that level.

## Progression

There will be multiple stages in the game: jungle, city and snowy tundra. Each stage will have its own unique art style, and props.

For each stage there will be multiple levels that the player has to complete in order to unlock the next stage. To unlock another stage, the player must collect a minimum number of stars in the previous stages.

## World

The trees in the "jungle stage" will be replaced by buildings in the city environment, and snowy trees in the snowy tundra environment.

Each stage described earlier will have it's own unique features.

### Jungle

When up in a jungle tree, the main character can grab a vine and drop kick a nearby enemy, avoiding a fight where he may get hurt. For this to work, the soldier must be close to the tree, and the player has to do some timing to eliminate the soldier right.

### City

Here the main character can climb above buildings and throw bricks in the soldiers heads.

### Snowy Tundra

There will be frozen lakes which the player can cut holes through so that the soldiers fall through the holes and sink into the frozen water. Of course, the main character must make sure that he's not seen by the enemies in order for this to work.

## Enemies

There will be multiple types of soldiers, each with different shooting patterns. When attacked, the main character must dodge the bullets of the soldiers, and so, the shooting patterns of the soldiers should be avoidable.

Some examples of shooting patterns that certain types of soldiers may use: 

* Constantly shoot bullets with a pistol in the direction of the player. The delay between the bullets should be long enough so that the player can avoid each individual bullet.

* Shoot multiple fast bullets in a certain fixed direction with a assault rifle, then stop for a few moments while the player can attack the soldier and prepare for the next attack. Before starting to shoot, a dotted line in the direction of the shooting will be shown to the player, so they can prepare for the attack.

* Grenade throwers - a soldier that constantly throws grenades in the direction of the player.

## UX

Bestest of bestest UX.

# Marketing

## Strategy

We will try to grow a Discord community of fans and provide them with weekly updates with the progress of the game. In order to bring people to our community, we'll constantly post videos on Reddit and Twitter. For the people that go viral, people will most likely ask what game that is, which is our opportunity to bring them to our community.

Once we are ready to release a Steam page, we'll make the page and then use our community and new posts on social media to get wishlists for the game. Our target is to get at least 7500 wishlists at the time of launch so we get at least 700 (about 10% the number of wishlists) sales so the game has a bigger chance of being successful on Steam.

# Tech

## Platform choice

The game is targeted towards PC Gamers, and thus it will be released on Steam. The control scheme is adapted for keyboard and gamepad as the game has 2D many platformer elements.

## Architecture schematic

For this game, we will use Unity with the 2D URP renderer. 
There will be 2 main scenes:

* Pre Loader - a scene which loads all the persistent data and assets
* Game scene - the scene where the game happens

To transition between menus, the canvases of the menus will be swapped accordingly.

For each level, there will be a separate scene, that has to be loaded on top of the Game scene when needed.

To save the number of stars for each level, we'll use a JSON file to store the numbers of stars for each level, and another JSON file for the settings of the game. We chose to use JSON files, as the game is single-player, so we don't really want to be that strict with anti-cheating measures. If he's a cheater, good for him.

We'll use the Steam Cloud Saves to make the JSON files persistent between computers.