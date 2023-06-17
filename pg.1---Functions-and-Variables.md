**Welcome to page 1 of the `PYSICS WIKI`!** <br>
This article includes basic function and variables inside the pyengine module.

# Basic Variables 🌃
### ``pyengine.WIDTH``
 - The width of the window. Changable before the `baba()` main function.
Example:  <br>
``pysics.WIDTH = 1000``

### ``pyengine.HEIGHT``
 - The height of the window. Changable before the `baba()` main function.
Example:  <br>
``pysics.HEIGHT = 750``

### ``pyengine.BG_COLOR``
 - Background color of the canvas. Changable before the `baba()` main function.
Example:  <br>
``pysics.BG_COLOR = "Red"``


# FUNCTIONS / CONSTRUCTORS 🌃
## Particles 🔴
Particles are basic 2d circles.
You can create a particle using this constructor: <br>
``pyengine.Particle(x,y,mass,size,color="",outline="")``
### Arguments:
* X - The x coordinate of the particle.
* Y - The y coordinate of the particle.
* MASS - The mass of the object.
* SIZE - Size of the object. In this case, it is the radius.
* COLOR [not required] - Color of the object in basic color names.
* OUTLINE [not required] - Outline color of the object in basic color names.

#### Example Usage:
pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Red"),

## Cubes 🟥
I know they are not cubes, they are squares. Anyway, this is just a 2d square.
You can create a cube using this constructor: <br>
``pyengine.Cube(x,y,mass,size,color="",outline="")``
### Arguments:
* X - The x coordinate of the particle.
* Y - The y coordinate of the particle.
* MASS - The mass of the object.
* SIZE - Size of the object. In this case, it is the radius.
* COLOR [not required] - Color of the object in basic color names.
* OUTLINE [not required] - Outline color of the object in basic color names.

#### Example Usage:
pysics.Cube(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Red"),

## Getting object values 🦴
Let's say you have created an object, and you wanna get the x coordinate of it.
We can do this easily using the type of objects list inside the engine.

For example, lets say we have a particle:
```python
particle = [
    pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Black")
]
```

And we execute the engine using the baba() main function:
```python
import pysics

particles = [
    pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Black")
]

pysics.baba(particle=particles)
```

This creates an interactive particle in the center of the screen, as you might know allready.
Now we can get this particles value using the `pyengine.particles[]` list.

```python
import pysics

particles = [
    pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Black")
]

pysics.baba(particle=particles,)
print(pysics.particles[0].x)
```
This code gets the x value of the first particle given.

You can also do other values like y, mass, size, color and outline.
You can also grab the vx and vy which are where the particle is going.I dont recommend you checking these out 
unless you know what you are doing.

The same list can be done for cubes which is `pyengine.cubes[]`

_NOTE: The order of the objects in the list are what you have provided in the argument of the baba() main function. So its the list you have_
_done earlier._

**Thanks for reading!**

