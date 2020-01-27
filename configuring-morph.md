Morph is created by morphFactory so every morph is standardized. Its first argument is duration and second argument is optional config object with options you really should know. 

Configured morph is nothing more than css class even if it involves complex molecules css transformations. More precisely - configured morph is an object with 'duration' property and 'action' method that applies morph's className to the picture.

Single morph has only one main property that is included in transitions (animation). However additional css can be applied. Refer to morphFactory manual.

There is one special morph: 'restructure' which clears previous morphs related to specified target ('picture', 'molecule' or 'atom') and specified property. This applies useful optimization technic for browsers animation called FLIP (first-last-invert-play). More in morph api.
Restructure is probably best morph to perform important animations. but it has to be preceded by another morph. Lets assume you used `fragmentize` morph which has by default target 'molecule' and property 'transform' and then you use `restructure(1000, { target: 'molecule', property: 'transform' }` - it will cause to remove fragmentize from picture but also will set update transitions on molecules to include 'transform 1000ms'. If you see `restructure(500)` it means it uses default values of target: 'molecule', property: 'transform'.