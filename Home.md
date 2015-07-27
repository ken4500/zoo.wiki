#Game Design

##Objective
**big world**  
*A goal of this game is expanding your world.*

In the first part of the game, you have a ant, and your range of vision is very small.
You fight with enemy creatures, and you can get coin.
You can get various kind of creature randomly with paying your coin.
When you can get big creature fortunately, your view expand.
In the last part of the game, you can see all over the world.


##Gameplay Mechanics
My game's core loop is simple.

Fighting enemy creatures by creatures you have.
When you win, you can get coins.
You can get new create by paying the coin.
If you get biggest create in the creatures you have, your view expand, and you can get bigger creatures.

How to fight enemy creatures is simeple too.

Enemy come form edge of screen. Tapping somewhere on screen gather your creatures.
And your creatures start to fight automatically if they get close to enemy creatures.


##Level Design
Getting bigger creature gradually become more difficult as your view get view.

##Technical

###Controls
* Tapping somewhere on screen gather your creatures when you are fighting with enemy
* Tapping box create a new creature

###Scenes
* TitleScene
* MainScene (menu, battle)
 * Gacha button - Paying you coin, you can get new creatures randomly.
 * Battle button - you start to battle in this scene.
 * Life - your life decrease when you battle.
 * ScaleBar - this indicates measure of your world length

###Class/CCBs
* Scene
 * title scene
 * main scene
* Node/Sprites
 * AbstractCreature (abstract superclass)
  * Ant
  * Beetle
  * Dog
  * etc
 * Gacha
 * 
* other class
 * UserDataManager
 * WorldManager
 * NetworkManger
 * SoundManager
 * Length

##MVP Milestones

###Week 1 (7/13 - 7/17/2015) - finishing MVP
* implement main scene
 * get creature
 * expand view
 * controll system that tapping gather you creatures
* implement tutorial

###Week 2 (7/20 - 7/24/2015) - finishing a playable build
* implement battle
 * emerge enemy creatures
 * Your creatures fight the enemies automatically when they get close.

###Week 3 (7/27 - 7/31/2015)
* implement multiplay battle
 * make lobby
 * design network protocol
 * make another world for multiplay battle


###Week 4 (8/3 - 8/7/2014) - finishing core game play
*increase contents and level design
 * prepare 50 kind of creature
 * adjust gacha probability
 * adjust enemy power

###Week 5 (8/10 - 8/14/2014) - polish the game
* animation
* effect
* level design