---
layout: post
title: "Lesson 9: Get Object Type"
date: 2025-05-01
categories: python
author: "evenblad3"
tags: [python]
---

In this lesson we'll be getting every objects in the scene, check the object type and exclude object that are not needed.

A great example of this is the [audio spectrum by BluePrintRandom](https://github.com/evenblad3/amprise).

We get a list of objects with **for** loop with `scene.objects` like so.

```py
try:
    import Range
except:
    import bge as Range
    
cont = Range.logic.getCurrentController()
own = cont.owner
scene = Range.logic.getCurrentScene()

def main():
    for obj in scene.objects:
        print(obj)
```

Turn off true level triggering, for now we'll just need to know this once only.
Run the engine and in the console you'll be having results like so.

![List of objects printed in the console, from Range Engine 1.5a default setup](https://i.postimg.cc/v8gJdvQt/list-of-objects.jpg)
*List of objects printed in the console*

Now to see what our object's type is, we'll use python's [f-strings](http://bc.vc/bo5x6fQ) which makes string formatting easier unlike C like syntaxes with `%s`, `%u`, `%c`, etc.
On 10th line we do like `print(f"{obj}: {type(obj)}")` replacing `print(obj)`. Now your console must be looking like this.

![List of objects printed with the object type in the console, from Range Engine 1.5a default setup](https://i.postimg.cc/y6jZs0vW/list-of-objects-with-type.jpg)
*List of objects printed with the object type in the console*

You might've learned how check whether a certain varible is an `int`, `bool`, `string`, etc. So here we check it with python's built-in `type()` function.
Now say you want to get a list of lights and change all of their colors to red, we can do it like so.

```py
def main():
    for obj in scene.objects:
        #print(f"{obj}: {type(obj)}")
        if type(obj) == Range.types.KX_LightObject: # <bge.types.KX_LightObject> in BGE/UPBGE
            obj.color = (1,0,0)
        else:pass
```

So, when you run the engine, you may find your environment slightly red which means it works! But you just need to turn off "Environment Lighting" just for now to see the whole scene in red.

![Demonstration of pythonic way of colorizing lights](https://u.cubeupload.com/ropap66508/aFs0Ii.gif)

That's all for today's lesson.

Project file not available :(
