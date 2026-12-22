---
layout: post
title: "Lesson 6: Spawn Objects"
date: 2025-05-01
categories: logic-bricks
author: "evenblad3"
tags: [logic-bricks]
---

### Setting Up

##### Read before you proceed

When you are spawning objects, the object which spawns it must be on active layer. And the object that is going to be spawned must be on invisible layer. In simple words, if you are spawning an enemy keep it on an invisible layer and keep the the spawner on active layer like this.

![](https://i.postimg.cc/CxnQ9R3N/l6-where-is-bro.jpg)<br>
*Spawning object example setup*

Spawning objects are easy lol. Ok first things first, add an Empty by pressing Shift+A. You can add any empties, I'll stick with Plain Axes.

![](https://i.postimg.cc/T3h612ZL/l6-add-empty.jpg)<br>
*List of available empties*

Place the empty wherever you want, I'll move the empty to **3** on **Z** axis.

##### Add Logic Bricks

Now added a sensor, I'll added a keyboard sensor and press a key. Add Edit Object actuator and on the Object, set the object you want to spawn. If you want your object to last forever (until the game runs or until some other object destroys it), Leave the Time: 0.00 as it is. Don't forget to connect the actuator to the sensor, only then it works 😊.

Now run the game and trigger the keyboard by pressing the key u set previously.

##### Linear and Angular Velocity

If you're wonder what those Linear Velocity: X: 0.00 | Y: 0.00 | Z: 0.00 and Angular Velocity: X: 0.00 | Y: 0.00 | Z: 0.00 does... It's just nothing but velocity created upon creation of that spawned object. When you spawn the object which was in the invisible layer, it just pushes/spins for an instance when spawned.

![](https://u.cubeupload.com/ropap66508/l6spawnvelocity.gif)<br>
*Linear and angualar velocity upon a created object for an instance*

Here the monkey object's Physics Type is set to Rigid Body. And btw download the project file here [project file](https://shorturl.at/mo049 "Discord, Mirror Link 1"), [Mirror Link 2](https://drive.google.com/file/d/1JxLxczRmPsCv_I1k6U03tCtXbOHCkmKg/view?usp=sharing "google drive link, i guess it stays active as long as i dont keep my hands on it...")

### How it can be used

This can be used when

*   spawning enemies
*   spawning charecters
*   spawning allies
*   spawning vehicles
*   spawning resources
*   spawning weapons
*   creating particle system
*   firing bullets
