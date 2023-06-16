## Welcome to <code> PYSICS </code> wiki!
### The in-development python physics module.

This module helps you simulate objects physics and create objects inside a window.

Here is an example code of doing this as mentioned in the  <code>readme</code>:

```python
import pysics

particles = [ # Particles list. Has to be in a list.
    pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10), # Creates a particle in the center of the screen, with the mass and size of 10
    pysics.Particle(pysics.WIDTH/2 - 50, pysics.HEIGHT/2 - 100, 5, 10)
]

cubes = [ # Cubes list, has to be a list
    pysics.Cube(pysics.WIDTH/2 + 50, pysics.HEIGHT/2 + 100,3, 20), # Creates a cube 50 pixels to the right and 100 pixels down of the center of the screen, with the mass of 3 and size of 20.
    pysics.Cube(pysics.WIDTH/2 + 100, pysics.HEIGHT/2 + 150,10, 30)
]

pysics.baba(particle=particles, cube=cubes) # Starts engine


```

If you wanna learn more about the functions which i recommend, check out the other pages!
