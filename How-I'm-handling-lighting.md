# Starting out
I started out knowing little to nothing about the subject. After I managed to draw stuff in the screen and slowly added scrolling, scaling and whatnot, at some point I decided I wanted to have lights. I started looking at blending modes and stumbled upon some simple tutorials.

I "sorta" understood what the gist was about and decided I needed to render a light buffer with the light colors and blend it with the unlit scene. This worked like a charm and I spent time refining how lights worked, what size/color they had, and even added some "advanced" effects, such as dynamic rotation and scaling.

## Adding simple shadows
At some point I decided I also needed shadows. My first dent at it was adding rounded shadows at the feet of every entity; I created a round gradient texture and drew it on screen; now I had a new problem: if I draw the shadow circles on the light buffer, it would affect whatever was being drawn "over" the shadow, because sprites would then get blended with the light buffer, now darkened by the shadow circle. I think my first hack was drawing the shadows on unlit buffer, after the floor tiles had been rendered, but before entities and everything else.

But then I decided I needed walls to have a volume so players could stand behind them and get partially occluded; up to this point, the floor & walls were all simply flat tiles, like a giant carpet; so I had to recreate wall tiles so the would have a height, and draw them (interleaved with entities) on a second pass, after drawing the floor tiles. This meant having 2 render passes:
1. First pass: floor
    1. Draw floor tiles in an unlit buffer
    2. Draw lights in a lights buffer, and add shadows there
    3. Blend the unlit buffer and light buffer into the output buffer
2. Second pass: walls and entities
    1. Sort entities so "farther apart" are drawn before "closer" ones.
    2. Draw entities in the unlit buffer. Interleave walls.
    3. Draw lights in a lights buffer, **but draw no shadows** (so they don't occlude entities)
    4. Blend the unlit buffer and lights buffer into the output buffer

This worked out well; I can't project shadows on top of entities, but in order to pull this trick well I'd need to have 3d information; otherwise each entity is actually a cardboard, and even the, I'd need to keep track of which shadows affect which entities, which would make rendering much more complex and expensive.

## Projected shadows
At some point I added projected shadows. I changed the code that was drawing lights so each light would first get drawn into a separate buffer, where I would cut away all the sections that were in shadow. My first approach was a crude one, and I only supported rectangles (not all entities would occlude, but those that would used their collision bounding box, which mostly but not always, looked good). This looked great in some level layouts but I noticed that on graphic cards that were not as powerful as my desktop the frame rate was dropping below 60 FPS. I had tried (and failed) for some time to understand how shaders worked and thought I'd find better answers in understanding them. Perhaps I could let the GPU do more of the heavy lifting.

## Playing with shaders
At some point I decided to do proper experimenting with shaders, so I set up standalone main classes within com.dungeon.desktop.shader package for playing with them.

### MultiSampleShadowCastTest
This was a first attempt at doing shader-based lighting and shadows. First I wrote a simple shader to determine the luminosity of each pixel based on the distance of the pixel being rendered and the light source position, having some parameters into account (such as "hardness" to control how light decays, and "range" to control how far from the source will light reach).

Then I worked with the shadows. I attempted to determine shadows directly on the shader.
The geometry segments (each one is 2 pairs of x,y coordinates), are passed to fragment shaders (i.e. each pixel), which checks whether there any segment intersects the line from the current pixel being rendered to the light source. If there's no intersection, the luminosity value is returned, multiplied by the light color, and adding the "ambient", shadow color, into account in the blend (so the light color slowly falls into the shadow color; not necessarily black).

Then I repeated this within a loop with a slight offset zero or more times (depending on the desired samples) to achieve soft lights. I added the concept of light radius, which is the physical radius of the light source (e.g. size of the light bulb itself, not how far it reaches), so all additional samples are projected from within the source's radius.

This has shown to be really expensive, because all the intersections need to be recalculated on every pixel of every frame. Plus, adding samples to achieve good looking shadows linearly degrades overall performance to a crawl. But it helped me grasp a lot better about shader performance, and how it rapidly degrades with loops and conditionals.

### SimpleShadowCastTest
Based on my previous finding, I decided to revisit a similar approach to the one I had in the game, but with much cleaner code and a couple of twists based on my newfound knowledge.

The first "twist" is that I wrote an umbra/penumbra shader to cheaply and precisely draw soft shadows. I first attempted at doing this degrade by manipulating vertex colors, but then I realized that while one edge of the triangle was completely dark and the opposing one, completely lit; there was no way of telling which should be the vertex color for the shared one between both edges. The way I fixed this is making a shader that does the degrade itself and compensates the grading scale so it shows up correctly in a triangle.

But also, I needed to add back this concept of light radius so I could have offset light origins for the same light; e.g. the "left-most" and "right-most" point of the light-bulb rim. This small difference (and all the light points in between) is what makes lights soft. This allowed me to draw 4 triangles instead of 2. The 2 middle ones would be completely dark (umbra) while the 2 at the sides would transition from complete dark to complete transparent (penumbra). Each intersecting segment generates a similar set of 4 triangles and they all get rendered with the same penumbra shader.

### NormalMappingTest
A different test I did was playing with normal mapping; I was curious to understand this for a while, so I started digging some material from the web, grabbed a texture to play with and wrote a shader (yes, I had to copy/past an example and fiddle with it until it finally began sinking into my skull). Once it clicked and I was able to make it work, I integrated it with `SimpleShadowCastTest`.

I also added some controller code to be able to add/remove lights, move/zoom the camera and create new geometry using the mouse. The final touch was doing some cleanup and packaging this into a coherent class for rendering lights: `LightsRenderer`. It would create and manage its own frame buffers and sprite batches, load the appropriate shaders and try its best to do optimal calls to the OpenGL wrapper; now that I better understand, I'm tossing away some of the abstractions that I built to help myself, since they end up making a lot of unnecessary calls and flushes.

## Better light decay
I noticed that even using shaders do draw lights, the outer rim was a visible cut. I realized light does not linearly decay, but rather, exponentially, as rays are scattered and bouncing. I googled exponential decay on google and found a few formulas. I also found a formula plotter where I played around with something that looked good enough (and which could be expressed as code a shader would run without crawling) and updated my shader. The results were a lot better; not only there were no longer visible rims but everything looked a lot smoother and more natural.