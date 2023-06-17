## Welcome to <code> PYSICS </code> wiki!
### The in-development python physics module.

This module helps you simulate objects physics and create interactive, throwable objects inside a window.

Here is an example code of doing this as mentioned in the  <code>readme</code>:

```python
import pysics

particles = [
    pysics.Particle(pysics.WIDTH/2, pysics.HEIGHT/2, 10, 10,color="Red"), # Creates a red particle in the center of the screen, with the mass and size of 10.
    pysics.Particle(pysics.WIDTH/2 - 50, pysics.HEIGHT/2 - 100, 5, 10,outline="Black",color="Red") # Nearly the same as the last one, but positions and the outline are changed.
]

cubes = [
    pysics.Cube(pysics.WIDTH/2 + 50, pysics.HEIGHT/2 + 100,3, 20,color="Purple"), # Creates a purple cube 50 pixels to the right and 100 pixels down to the center, with the mass of 3 and size of 20
    pysics.Cube(pysics.WIDTH/2 + 100, pysics.HEIGHT/2 + 150,10, 30,color="Blue")
]

pysics.baba(particle=particles, cube=cubes) # Starts engine. Engine go vromm vromm
```

If you wanna learn more about the functions which i recommend, check out the other pages!
