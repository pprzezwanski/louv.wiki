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