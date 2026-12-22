---
layout: post
title: "Lesson 10: Animations"
date: 2025-05-01
categories: python
author: "evenblad3"
tags: [python]
---

We'll be playing animations, control the animation playback type and control the animations from logic bricks.

## Making Our Animation

Create a simple cube animation by either moving, rotating or scaling it.
I've made an animation that lasts for 40 frames.

![Simple 'jump' Animation](https://u.cubeupload.com/ropap66508/dwaVF4.gif)
*Simple 'jump' Animation*

After making our animation, we go to **Dope Sheet** and rename our animation `CubeAction` to just `jump` for our convenience. Now let's move to the coding part.

## Code

In our main function create a parameter named `cont` for the controller, there's no need to define it for now.

#### Tip!

Your function which is used by the controller will need 0-1 argument.
If you have no argument you'll need to create it like this, which cannot be a good way to do everytime.

```py
import Range
def main():
    cont = Range.logic.getCurrentController() # Not a good idea :(
    own = cont.owner
    cont.activate(cont.actuators["lala"])
```

If you create your function with a single arugument you'll need to create it like this, which is a better way. If your code doesn't have any functions or attributes from **Range** there's no need to import the module.

```py
def main(cont):
    own = cont.owner
    cont.activate(cont.actuators["lala"])
```
 
 The reason why do we need only 0 or 1 argument is it accepts only one or you'll end up getting an error.

We'll need to play our animation now so we need the function `playAction()` and our code looks like this.

```py
def main(cont):
    own = cont.owner
    own.playAction("jump", 0, 40)
```

Now our cube must be jumping. Jumps once if you haven't turned on true level triggering.

![cube jumping](https://u.cubeupload.com/ropap66508/iiMJQr.gif)
*Cube Jumping*

###  Detailed look at the playAction function

The `playAction` has parameters like this and we'll look at the basics for now.
Or you can look at [the docs](https://rangeengine.tech/api/14/html/api/bge.types.KX_GameObject.html#KX_GameObject.playAction) if you want.

```py
playAction(name, start_frame, end_frame, layer=0, priority=0, blendin=0, play_mode=KX_ACTION_MODE_PLAY, layer_weight=0.0, ipo_flags=0, speed=1.0, blend_mode=KX_ACTION_BLEND_BLEND)
```

- **name** (string) – the name of the animation
- **start_frame** (float) – the start frame of the animation
- **end_frame** (float) – the end frame of the animation
- **priority** (integer) – play this animation if there isn't an action currently playing in this layer with a higher (lower number) priority. The lower the number set for the priority, the higher the priority given to the animation.
- **blendin** (float) – the amount of blending between this animation and the previous one on this layer. Helps to have a transition between two animations smoothly.
- **play_mode** (one of [these constants](https://rangeengine.tech/api/14/html/api/bge.logic.html#gameobject-playaction-mode)) – the playback mode
- **speed** (float) – the playback speed of the action as a factor (1.0 = normal speed, 2.0 = 2x speed, etc)
- **blend_mode** (one of [these constants](https://rangeengine.tech/api/14/html/api/bge.logic.html#gameobject-playaction-blend)) – how to blend this layer with previous layers

### Controlling Logic Bricks

Now we'll control our logic bricks with python, btw you can clear the python code.
Add an **Action** actuator and rename it as `anim_actu`, we will select our `jump` animation and set the end frame with python.
Your **action actuators** are bascially `BL_ActionActuator` with with you can do a lot. To get our actuator we do like so.

```py
def main(cont):
    own = cont.owner
    if cont.sensors["Always"].positive:
        anim_actu = cont.actuators["anim_actu"] # Got our actuator
        anim_actu.action = "jump"  # Animation name
        anim_actu.frameStart = 0.0 # Start frame
        anim_actu.frameEnd = 40.0  # End frame
        cont.activate(anim_actu)   # Activating our actuator
```

Now if we run the engine, our animation must be working.
