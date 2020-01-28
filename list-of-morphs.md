For common morph options, special morphs and general morph configuring refer [configuring morph](https://github.com/pprzezwanski/louv/wiki/configuring-morph)

## Table of contents:
* [transform](#transform)
* [fragmentize](#fragmentize)
* [cylinderize](#cylinderize)
* [offscreen](#offscreen)

***

## transform.
Transform set css transform.
Target: unspecified (has to be specified in morph configuration..
Property: 'transform'.

`import transform from 'louv/lib/morphs/transform'` or `import { transform } from 'louv'`   

### Options: 

#### translate
* type: object[string]
* default: { x: '0', y: '0', z: '0' }. 
* specifies css translate. Any properties can be supplied since it will deeply extend default value. For example we can write { x: '100px' } and it will result in { x: '100px', y: '0', z: '0' }

#### rotate
* type: string
* default: '0deg'. 
* specifies css transform rotate2d. However if we add rotateVector property it will rotate around this vector.

#### rotateVector
* type: object[string]
* default: null. 
* specifies css rotate3d first three value that descrive 3d vector around which rotation is made

#### scale
* type: number | object
* default: 1
* if number specifies css transform scale, while if type of object it specifies transform scale3d. Any object's properties can be supplied since it will deeply extend default: { x: '1', y: '1', z: '1' }

#### skew
* type: object
* default: { x: '0', y: '0' }
* specifies css transform skew. Any object's properties can be supplied since it will deeply extend default: { x: '0', y: '0' }

#### transformOrigin
* type: string
* default: 'center'
* specifies css transform-origin property 

***

## fragmentize.
Fragmentize has ability to scale pictures molecules and make a gap between them.
Target: 'molecule'.
Property: 'transform'.

`import fragmentize from 'louv/lib/morphs/fragmentize'` or `import { fragmentize } from 'louv'`

### Options: 

#### scale
* type: number
* default: 0.2
* specifies how molecules will be scaled

#### absoluteGap
* type: number
* default: 0
* specifies additional gap between molecules measured in pixels

#### scaledGap
* type: number
* default: 0
* specifies additional gap between molecules set as percentage of its size

### cornerOriented
* type: boolean
* default: false
* specifies if molecules should be scaled and gaps applied relatively to top left corner instead of pictures center

***

## cylinderize.
Has ability to make 3d cylinder like shape from a picture (or a wave with sType option)
Target: 'molecule'.
Property: 'transform'.

`import cylinderize from 'louv/lib/morphs/cylinderize'` or `import { cylinderize } from 'louv'`

### Options: 

#### angleInRadians
* type: number
* default: Math.PI / 14
* specifies the angle between adjacent columns

### sType
* type: boolean
* default: false
* if true two half of the picture are curved in opposite direction what result in wave effect.

***

## offscreen.
Moves the target to beyond the window in specified angle.
Target: unspecified (has to be specified in morph configuration.
Property: 'transform'.

`import offscreen from 'louv/lib/morphs/offscreen'` or `import { offscreen } from 'louv'`

### Options: 

#### Angle
* type: number
* default: 90
* specifies the angle (in degrees) of shifting the target.