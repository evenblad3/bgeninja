---
layout: post
title: "Lesson 10: Changing Cameras"
date: 2025-05-01
categories: logic-bricks
author: "evenblad3"
tags: [logic-bricks]
---

### Making it

Changing cameras can be used in creating cutscens, changing views, etc. First things first, fire up BGE and open up logic editor.

##### Creating cameras in the scene

Having the 3D viewport opened (its open by default lol), add some cameras like 2 - 3. Don't forget to rename your camera to whatver name you want so you know that it is the main one. I'll 3 cameras and keep them in different positions and angles. Something like this.

![](https://i.postimg.cc/Mp48Q2Ss/l10-cam-3.jpg)<br>
*3 Cameras in the scene*

##### Creating the logic

Now dive into logic editor and select your main camera if you haven't selected. Add 3 Keyboard sensors and 3 Scene actuators. Press 1,2 and 3 for the three keyboard sensors respectively. Change the Mode of all Scene actuators, from Restart to Set Camera so that we can switch between cameras by pressing the 1,2,3 keys on the keyboard.

Connect the sensors to the actuators, 1st sensor to 1st actuator, 2nd one to 2nd, and 3rd one to 3rd like this.

![](https://i.postimg.cc/bNW60zZ2/l10-cam-sw-setup.jpg)<br>
*Example setup of camera switching*

Run the game.

Download the [project file](https://drive.google.com/file/d/10Nqf5ps3NQ-mg7wGduKRmnIPRfJh9SaY/view?usp=sharing).

### Common problems and fixes

##### for Laptop Users

If you are a laptop user and don't have Numpad on your keyboard, you'll find a red colored Fn key on it. And on your **QWERTY** keys, you'll find some red colored numbers, special characters on it and some icons on **Function Keys**.

![](https://techwelkin.com/wp-content/uploads/2014/04/laptop-keyboard-numpad.jpg)<br>
*Numpad numbers in laptop keyboard*

Press the Fn key and press the letters which has numbers on it. That should work. This happens when users who don't have numpad on their keyboard may have Emulate Numpad turned on in **Blender User Preferences**.

![](https://u.cubeupload.com/ropap66508/rLjUy.png)<br>
*Emulate Numpad option turned on*

Happy learning!
