## Louv (default import, an es6 class) methods:

* **presentPicture(optional arguments plained below)** present specified picture with scenario given by picture data-scenario or if not set will take next scenario from scenarios array.
* **hidePicture()** hide picture with current scenario's phase 'hide'
* **loop(optional arguments plained below)** present specified picture and create a promise based loop
* **unloop()** break current loop
* **next(optional arguments plained below)** hide current picture and present next one (or previous with option { upstream: true })
* **pause()** finish current morph and pause current scenario
* **continue()** continue current scenario
* **hide()** hide gallery by setting style.opacity = '0'
* **show()** show gallery by setting style.opacity = '1'
* **deactivate()** apply class with { display: none } on gallery element
* **activate()** remove class with { display: none } from gallery element
* **flatten(shrink = true):** make gallery occupy only one browsers layer and shrink as kind of soft deactivation that does not produce big recalculate style durations. With option shrink = false picture will not shrink. 
* **unflatten**make gallery fully activated and its every morph occupy one browsers layer

#### Methods 'loop', 'presentPicture', 'next' optional arguments:
* if typeof 'number': it will be interpreted as id
* if typeof 'function': it will be interpreted as callback that will be executed before animations, with current picture as the argument
* if typeof 'object': it will be interpreted as object with options:

  * startInLoop: if preCallback is set it will appear in every loop beginning with loop number specified in this option
  * endAfterLoop: if preCallback is set it will appear in every loop until next loop after specified in this option
  * upstream: if true it will choose previous picture instead of next
  * preCallback: callback that will be executed before animations, with current picture as the argument

## Molecule data:
Every LouvPicture is made of molecules, each of which has its own object with data that can be used by morph to calculate css:
* **position { top, left }**: position absolute in px
* **size { x, y }**: molecule size in px
* **fromCorner { x, y }**: molecule coordinates counting from top left corner (x is a column, y is a row), in example: { x: 5, y: 2 } means that molecule is in sixth column from left and third row from top
* **fromCenter { x, y }**: molecule coordinates counted from center, in example: { x: -2, y: 3 } means that molecule is in third column to the left from center column and fourth row down from center row
* **totalIn { x, y }**: how many molecules are in this column (x) and how many molecules are in this row (y)

some data may be added in the process of morph iteration



 
