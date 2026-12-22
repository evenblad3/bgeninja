---
layout: post
title: "Lesson 7: Collision"
date: 2025-05-01
categories: logic-bricks
author: "evenblad3"
tags: [logic-bricks]
---

We'll be making working with collisions and with this, we can do a lot like if a car scratches a wall create sound, if a character is hit he makes noise, if he jumps make jump sound, and so.

##### What we'll be making

We'll be doing this: when the charecter picks up a coin, a sound plays (you know what sound it is).

##### Getting Sounds Ready

Take a model from the internet, one of the cool asset site is [OpenGameArt](https://opengameart.org/ "fr fr"), it got lot of cool stuff like textures, sounds, characters, and more! Okay now back to our business, take a sound from that website and fire up the engine.

##### \*gets a coin\*

Yes, we want our player to get the coin and play that sound. So, make a player setup with which you can move and do stuff or you can get one from [here](https://drive.google.com/file/d/12IZYkjg5OLtjz3cevIwKNmmIxTIiUb8j/view?usp=sharing). And then we'll be making a coin that disappears when the player hits it and plays the coin sound.

Add an object that represents the coin (or you can model a very simple one by adding a circle, filling the circle with a face and extruding) and keep the coin selected.

##### The Logic

We can detect this collision stuff by either by material or property. Let's get our hands dirty with property. Add a property to our player by opening up properties panel or that side thing that shows up when you press N

![](https://u.cubeupload.com/ropap66508/coinne.gif)<br>
*Adding a property "coin"*

You can set it as float, int, timer, bool or str. Leaving as it is recommended (which is float by default).

Select the player, add a Collision sensor. Add a sound actuator, connect them both and select the sound which you want to play. In the Property field, type the name of the property of the object that represents coin (we renamed it as coin). Just in case if the audio doesn't play fully, in the sound actuator that plays the coin sound, set the Play Mode to **Play End**.

Let's run the game to see if that really worked lmao

Testing the collision stuff which is almost complete

mmm... the sound plays but we forgot one thing. Which is to make the coin disappear! Let's select the coin, turn on Ghost in the Objects Physics. This actually makes the coin like ghost, which can clip into objects not reacting to collisions but can detect collision. Almost ready, make sure you have the coin selected (sorry lol) and add a collision sensor. Click on the M/P which toggles the mode that looks for a certain material. Click on that field and select your player's material. Add an Edit Object actuator, set the Edit Object to End Object.

This means, the coin looks for an object that has that player material and if that object collides, the coin ends it life. Don't forget to connect them, only then it works. Now run the game!

[Here is the project file](https://drive.google.com/file/d/1sEMpGx4vC5w-icPPGDzgXaLGfjy1NYDI/view?usp=drive_link).
