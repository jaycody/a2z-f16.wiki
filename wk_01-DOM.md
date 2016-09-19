### my notes for wk_01-DOM

## DOM Manipulation
[my gung-fu for this exercise][3]
### create HTML elements in p5.js

#### create common HTML elements
`createCanvas()`  
`createP()`  
`createDiv()`  
`createButton()`  
`createImg()`  

#### use `createElement()` for all other elements
`createElement('<HTML tag>', '<content>');`  
example  

`createElement('h1', 'created by createElement');`  

### manipulate DOM elements
The create functions make objects that hold all the information about that element and allow you to execute functions on that object. Example: Call the following functions on HTML objects.  
`position()` - applies absolute positioning to an element   
`html()`  - change the CONTENT of an element

### Handling DOM Events with Callbacks

### Interact with DOM with sliders, buttons and text inputs

### Other events and inputs  
[7.6 shiffman vid][4]
`mouseOver()`  
`mouseOut()`  
`changed()`
`input()`


-----------------
## Misc
`clear()` when called in draw instead of `background()` makes the canvas transparent