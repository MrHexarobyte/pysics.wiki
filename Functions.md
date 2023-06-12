# **`FUNCTIONS`**

Currently, pysics has 2 main functions:
* `pysics.Object.create(type, velocity, bounce_coefficient, size, pos, color, name)`
* `pysics.baba(width, height, window_name)`

***

### Object.create()
Creates an object with given arguments which are:
* Type (str) 🗒️ - Currently, only type of object is rectangle which is coded as ``"rect"``, do not make this anything else.
* Velocity (int) 🔢 - Velocity of the object. Basically the speed it will go in. Negative velocity will make it go up.
* Bounce Coefficient (int) 🔢 - This is an in-development value. Make sure to make it ``-1``. Or else it might break.
* Size (int) 🔢 - Size of the object in pixels. For now you can only do a cube so this is the 1 side of the cube.
* Position (list of int's) 🔢 - The list consists of 2 integers, x and y. example: `[175,0]` means it is gonna place it in the `175 x` and `0 y`
* Color (str) 🗒️ - Insert any tkinter supported color. Example: ``"blue"``
* Name (str) 🗒️ - The objects name. This is for when you create multiple objects or when you want to control an object. _Note: This is required._
### baba()
Creates the window and starts the engine.
* Width (int) 🔢 - Width of the window.
* Height (int) 🔢 - Height of the window.
* Window Name (str) 🔢 - Text in the `titlebar` of the window.

