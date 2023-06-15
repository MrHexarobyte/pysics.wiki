## Welcome to <code> PYSICS </code> wiki!
### The in-development python physics module.

This module helps you simulate objects physics and create objects inside a window.

Here is an example code of doing this as mentioned in the  <code>readme</code>:

```python
import pysics

particles = [ # Particles in a list. Have to put them in a list.
    sa.Particle(sa.WIDTH/2, sa.HEIGHT/2, 10, 10), # Creates particle in the middle of the screen with the mass and size of 10
    sa.Particle(sa.WIDTH/2 - 50, sa.HEIGHT/2 - 100, 5, 10)
]

cubes = [ # Cubes in a list. You have to put them in a list
    sa.Cube(sa.WIDTH/2 + 50, sa.HEIGHT/2 + 100,3, 20), # Creates a cube with the mass of 3 and size of 20.
    sa.Cube(sa.WIDTH/2 + 100, sa.HEIGHT/2 + 150,10, 30)
]

sa.baba(particle=particles, cube=cubes) # Starts engine

```

If you wanna learn more about the functions which i recommend, check out the other pages!
