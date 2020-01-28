### Table of content:
* [about morph](#about-morph)
* [morph common options](#morph-common-options)
* [special morphs](#special-morphs)
  * [fadein gallery](#fadein-gallery)
  * [fadeout gallery](#fadeout-gallery)
  * [restructure](#restructure)

## About morph

Morph is created by morphFactory so every morph is standardized. Its first argument is duration that defaults to 0 and second argument is optional config object.

Configured morph is nothing more than css class even if it involves complex molecules css transformations. More precisely - configured morph is an object with 'duration' property and 'action' method that takes louv's picture as an argument and applies morph's className to the picture. This 'action' method return a promise that resolves when morph's transition is finished. 

`import cylinderize from 'louv/lib/morphs/cylinderize'`

In above example cylinderize is a morph. It has to be executed with or without arguments to produce a configured morph object with duration property and action method. If used as standalone module action method will need one argument - LouvPicture instance.

Single morph has only one main property that is included in transitions (animation). However additional css can be applied. Refer to morphFactory manual.

## Morph common options:

#### parallel
* type: boolean
* default: false (except fadeinGallery and fadeoutGallery where it is parallel by default)
* if true it will fire next morph immediately along with current one

#### delay
* type: number
* default: 0
* specifies the delay in applying the morph class. This delay is counted from previous morph end

#### target
* type: string
* possible values: 'gallery', 'picture', 'molecule', 'atom' 
* default: 'molecule'
* specifies which html object will be modified. Most of morphs have this parameter strictly specified but for some of them like restructure, transform, offscreen or filterize this parameter is crucial

#### property
* type: string 
* default: 'transform'
* specifies which css property will be modified and transition by this morph. Most of morphs have this parameter strictly specified but for some of them like restructure, transform, offscreen or filterize this parameter is crucial

#### onebyone
* type: object
* default: {
 interval: 50,
 step: 'molecule', // 'line'
 startFrom: 'first', // or last
 delay: false, // or true
 duration: false, // or true
}
* specifies if molecules should be delayed (and/or be gradually longer) one by one ( one by one molecule or line of molecules) with specified interval. Object supplied as onebyone option will extend default config so as its minimal configuration to see some effect we should write for example { delay: true }

### Every morph apart from above common options has also its own. [Please refer to morphs manual](https://github.com/pprzezwanski/louv/wiki/morphs-options)

## Special morphs:
 
### restructure 

Restructure clears previous morphs related to specified target and specified property. This applies useful optimization technic for browsers animations called FLIP (first-last-invert-play) which uses that fact that browser performs better when coming back to 'transform: none' than to applying a transform. Thats why restructure is probably best morph to perform important animations. 

Restructure has to be preceded by another morph to make some effect. Lets assume we used `fragmentize` morph which has by default target 'molecule' and property 'transform' and then we use `restructure(1000, { target: 'molecule', property: 'transform' }` - it will cause removal of fragmentize class from picture (because it has the same target and property) but also will update transitions on the target (in this case 'molecules) to include 'transform 1000ms'. If you see `restructure(500)` it means it uses default values of target: 'molecule', property: 'transform'.

### fadein-gallery

A must have in morphs chain in 'present' phase of scenario since by default each picture is initially hidden.
It is by default parallel and accepts only one argument - duration.

### fadeout-gallery

Probably should be always included in morphs chain in 'hide' phase of scenario.
It is by default parallel and accepts only one argument - duration.