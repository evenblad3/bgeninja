---
layout: post
title: "Lesson 3: Enemy Stuff"
date: 2025-05-01
categories: logic-bricks
author: "evenblad3"
tags: [logic-bricks]
---

##### Building the Navmesh

Add a plane and add some cubes intersecting the plane something like this.

![](https://i.postimg.cc/BbDjdcC3/l3-level.jpg)<br>
*Example setup of ground for enemy path finding*

And then we must create a **Navmesh** to make the enemies follow our character. Let's create a navmesh by selecting the ground and press Spacebar search for navigation and select Mesh: Create Navigation Mesh. And it must look something like this.

![](https://i.postimg.cc/qM3qRLyH/l3-nav-ex.jpg)<br>
*Example setup of ground for enemy path finding*

You may also find your navmesh screwed up something like this.

![](https://u.cubeupload.com/ropap66508/l3navundersirable.jpg)<br>
*Navmesh screwed up*

You have to actually select the faces and then delete them, you may also find the navmesh having some areas black in color. Delete them.

##### Playable Setup

So you want to make an enemy follow your character, let's do it. Make a player setup or [get it here.](https://drive.google.com/file/d/12IZYkjg5OLtjz3cevIwKNmmIxTIiUb8j/view?usp=sharing)

Now add an object or import a 3D model if you want it to be as an enemy. Select it and dive into the logic editor.

##### Path following logic

Add an always sensor and add a Steering actuator. Set the Behaviour from Seek to Path Following. If you want to know how the path following is happening you can enable Visualize which is located at the bottom. Set the Target Object to your player object and Navigation Mesh to the navmesh we just created moments ago.

Run the game and if it works, nice. Else, delete the navigation mesh and create one again. Make sure you don't mess them and making them not to work lol. And if you want to mess with the project file, [here](https://drive.google.com/file/d/1dw60UwzdVpID4IZVfpdmw-5J4-5s7obE/view?usp=drive_link) it is. And [here](https://drive.google.com/file/d/1xhuPEDmSc8WjgfQ68WSkPlK2CipeH-JF/view?usp=drive_link) is another one.

![](https://i.postimg.cc/kMBsY17z/Record-2024-05-17-10-13-16-948.gif)<br>
*Final result of our navmesh*

Oh also, if your any of your characters sinking on the ground, change the object's Physics Type from Static to Dynamic.

![](https://i.postimg.cc/NF95Bw5y/change-mode.gif)<br>
*Changing the object's physics type*
