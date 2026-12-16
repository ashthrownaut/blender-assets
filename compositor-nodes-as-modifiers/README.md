Blender asset library repository for **Compositor nodes as modifiers**.

It provides a set of convenient node groups which can be simply dropped in as
scene effects (for Scene type compositor) or strip modifiers (for Sequencer type
compositor). Each node group exposes a single built-in compositor node that can
be easily used as an image filter or image generator. Only those compositor
nodes are exposed where the majority of important inputs are available via
sockets.

Available for Blender version 5.3.0 and above. Use this asset library via remote
URL:
`https://ashthrownaut.github.io/blender-assets/compositor-nodes-as-modifiers/`.
Planned to be uploaded as an asset library on Blender extensions online.

The library covers nodes in these categories:
* Color
* Color > Adjust
* Creative
* Filter
* Filter > Blur
* Texture
* Transform

Examples:

(1) Create a color strip. Add a strip modifier with one of the texture nodes e.g.
`Noise Texture strip modifier`. Add other modifiers such as `Gamma strip modifier`, `Exposure strip modifier` or
`Brightness/Contrast` to animate the overall brightness of the strip. Now this
strip can be used as a mask. Animate the effect via the strip modifier
parameters using keyframes or drivers.

![Illustration of generating a mask](screenshot-1.png) 


(2) Create a crossfade transition between two strips. Add a `Blur strip modifier` or `Vector Blur strip modifier` and update its parameters to create  blur effects. Animate the amount of blur using keyframes or drivers.

![Illustration of blur on a transition](screenshot-2.png) 

![Illustration of motion blur on a transition](screenshot-3.png) 

(3) For the scene compositor, stack creative effect nodes such as `Kuwahara modifier` and `Posterize modifier` using compositor scene effects tab.

![Illustration of posterize and kuwahara effect combined](screenshot-4.png) 


Video illustrating how to apply strip modifiers with keyframes to animate the effect:

https://github.com/user-attachments/assets/a96f1811-ee23-4616-8aa7-8d04dbe6e1e7
