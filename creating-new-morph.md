To create new morph please use morphFactory.
The best way to learn how it work is to study already created morphs.
MorphFactory accepts two arguments:
1. morph unique name
2. morph config

Morph config options:

### property
* type: string
* default: 'transform'
* specifies which css property will be modified and transitioned by this morph.

### propertyValue
* type: function 
* default: undefined
* specifies how morph's property will be changed. If propertyValue return value is a string it will be applied to the target. If propertyValue returns a function it will be iterated thru all molecules and calculated css

### additionalCss
* type: function
* default value: undefined
* a function that returns cssText that is not main property

### defaultConfig
* type: object
* default: null,
* specifies this morph specific options default values