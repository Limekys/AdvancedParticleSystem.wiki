# Advanced Particle System wiki

## Compare
![Simple particle code example](https://i.ibb.co/d4CSBnC/Advanced-Particle-System-example-1.png)

## Simple example
All functions looks like standart gms particle system. We are create particle system, emitter and particle type.
![Simple example init](https://i.ibb.co/nP8m1Ys/image.png)

For our particle system to work, we need to add a step function to the step event. And of course to create our particles need to run burst function almost like the standard system, all functions look identical, except that at the beginning ascribed to "advanced_".

![Step and Burst function](https://i.ibb.co/g39Cnz3/image.png)

But in order for our particles to be visible, they need to be drawn on the screen, for this you just need to run the draw function in the "draw" event.

![Draw function](https://i.ibb.co/6mhYV4m/image.png)

Done!

![Simple particle example](https://i.ibb.co/nbL5zTJ/Simple-particles-for-wiki-1.gif)

***

## Why advanced?

