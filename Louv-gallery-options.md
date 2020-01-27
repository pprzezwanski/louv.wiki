```
const instanceOfLouv = new Louv(configurationObject)
```

Louv configuration object has several options.

### selector
* type: string
* default: '[data-louv]'
* specifies selector of html element containing sources that should become louv pictures

### passive
* type: boolean
* default: false
* specifies if Louv instance after initialization should not automatically start loop method.

### type
* type: string
* default: 'image'
* specifies what type of pictures should Louv instance produce.

### scenarios
* type: array
* default: [initialScenario]
* array of scenarios that will be applied one after another unless some source for the picture has specified data-scenario-someId.

### preloadAllPictures
* type: boolean
* default: true
* specifies if Louv instance should preload src for all pictures. If not it will load only one and resolve its promiseTo.beReady promise

### preloadPictureCss
* type: boolean
* default: true
* specifies if Louv instance should preload css for all morphs before start playing scenario of current picture. If not only first morph's css is loaded and as soon as first morph is completed next morph is calculated and loaded.

### preloadAllCss
* type: boolean
* default: true
* specifies if Louv instance should preload all pictures and all morphs css css before resolving its promiseTo.beReady promise

### globalWaitAfterPresent
* type: number
* default: null
* specifies if Louv instance should overwrite scenarios individual 'wait' amount 

### globalWaitAfterHide
* type: number
* default: null
* specifies if Louv instance should overwrite scenarios individual 'waitAfter' amount

### loadingMessage
* type: boolean
* default: true
* specifies if Louv instance should create loading message styled in louv.scss

### upstream
* type: boolean
* default: false
* Specifies if the direction of loup should be upstream that means that loop always chooses previous picture.

### width
* type: number
* default: 100
* specifies max width of the picture given as percentage of containers width

### height
* type: number
* default: 100
* specifies max height of the picture given as percentage of containers height