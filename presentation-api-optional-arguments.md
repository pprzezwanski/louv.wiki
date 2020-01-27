Methods 'loop', 'presentPicture', 'next' optional arguments. It check every argument against its 'type of' and creates configuration object::

* if typeof 'number': it will be interpreted as id
* if typeof 'function': it will be interpreted as preCallback that will be executed before animations, with current picture as the argument
* if typeof 'object': it will be interpreted as object with options:

  * startInLoop: if preCallback is set it will appear in every loop beginning with loop number specified in this option
  * endAfterLoop: if preCallback is set it will be executed in every loop until next loop after specified in this option
  * upstream: if true it will choose previous picture instead of next
  * preCallback: callback that will be executed before animations, with current picture as the argument