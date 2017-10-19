Welcome to the dungeon wiki!

For now, this is a messy collection of random thoughts. I guess I will start sorting it out as the project matures.

Some thoughts:
* Characters:
* * Witch character: throws explosive pumpkins (AoE) and cat bullets
* * Scavenger: gather scraps from dead bodies and lying stuff and builds turrets with that resource. Needs some basic attack, though. I thought about low-damage hammer that also repairs his contraptions. Maybe he can lay mines too.
* * Archer: instead of simply firing in the current facing direction, it should stop the character from moving and display an arrow pointing to the aim direction. Once the button is released, the arrow is fired. Of course it should be very high damage (cons: very slow, pros: very precise and high damage).
* * We could have halloween-themed characters, or they could simply be skins of existing ones.
* Controls
* * The aiming mechanics mentioned in the archer means we can't simply keep the direct mappings as right now (where a button or stick moves the character directly). We need a layer of abstraction that receives these signals and interprets them differently:
* * * E.g. Moving the stick right moves the character, in one situation, but moves the aim instead, if the character is holding down the aim button.
* * * I need to think about it
* Projectiles
* * We can expand the AnimationType enum, so it has fly animations on 4 directions (8 if we are too greedy), instead of just 1 + explosion
* Effects
* * These can be stitched from different parts
* * * E.g. A ray of light can have a base section (where it hits the floor) and the actual ray, that stretches all the way up to the sky (this could actually be 1 px high).
* * Also we can have rendering effects (such as flicker, to indicate temporary vulnerability, or transparency; not sure if we can easily add other effects with this engine, such as additive, etc).
* * Maybe also global effects (such as shaking the whole screen)
* HUD
* * We need to explore bitmap fonts
* * Some elements may be displayed inside a box, which will have borders, corners and fill, all of which will be texture regions
* Value interpolation for animation
* * I've been thinking that in order to have smooth animations, we can have different 'value animators', which produce intermediate values between a 'origin' and a 'target' value. Intermediate values can be generated linearly or with some other function (e.g. sine), and the input of that function can be a number from 0 to 1, or optionally an arbitrary input that lies between previously declared minimum and maximum value (e.g. time)
* * These could be constructed through factory methods and used in a bunch of places (smoothing the camera, animating HUD elements, etc).