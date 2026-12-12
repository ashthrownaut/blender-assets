Blender asset library repository for **Compositor nodes as scene effects and strip modifiers**.

It provides a set of convenience node groups which can be simply dropped in as scene effects (for Scene type compositor) or strip modifiers (for Sequencer type compositor).
Each node group in the library exposes a single compositor nodes that can be easily used as an image filter or image generator, where the majority of important inputs are available via sockets.

It covers nodes in these categories:
* Color
* Color > Adjust
* Creative
* Filter
* Filter > Blur
* Texture
* Transform

VSE examples:
* Create a color strip. Add a strip modifier with one of the texture nodes e.g. `Checker Texture modifier`. Now this strip can be used as a mask. Animate the texture via the strip modifier parameters using keyframes or drivers.
* Create a wipe between two strips. Add a `Vector Blur modifier` node and update the parameters to create a dynamic motion blur effect. Animate the amount of blur using keyframes or drivers.
