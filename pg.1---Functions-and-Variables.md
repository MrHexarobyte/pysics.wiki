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
