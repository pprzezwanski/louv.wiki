Table of contents:
* [Fragmentize](#Fragmentize)
* [Cylinderize](#Cylinderize)
* [Offscreen](#Offscreen)

## Fragmentize.
Fragmentize has ability to scale pictures molecules and make a gap between them.
Target: 'molecule'.
Property: 'transform'.

Options: 

### scale
* type: number
* default: 0.2
* specifies how molecules will be scaled

### absoluteGap
* type: number
* default: 0
* specifies additional gap between molecules measured in pixels

### scaledGap
* type: number
* default: 0
* specifies additional gap between molecules set as percentage of its size

### cornerOriented
* type: boolean
* default: false
* specifies if molecules should be scaled and gaps applied relatively to top left corner instead of pictures center

***

## Cylinderize.
Has ability to make 3d cylinder like shape from a picture (or a wave with sType option)
Target: 'molecule'.
Property: 'transform'.

Options: 

### angleInRadians
* type: number
* default: Math.PI / 14
* specifies the angle between adjacent columns

### sType
* type: boolean
* default: false
* if true two half of the picture are curved in opposite direction what result in wave effect.

***

## Offscreen.
Moves the target to beyond the window in specified angle.
Target: unspecified (has to be specified in morph configuration.
Property: 'transform'.

Options: 

### Angle
* type: number
* default: 90
* specifies the angle (in degrees) of shifting the target.