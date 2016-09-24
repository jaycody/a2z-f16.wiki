### my notes for wk_01-DOM

## DOM Manipulation
[my gung-fu for this exercise][3]
### create HTML elements in p5.js
[7.2 shiffman vid][7]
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

### manipulate DOM with html() and position() 
[7.3 shiffman vid][6]  
The create functions make objects that hold all the information about that element and allow you to execute functions on that object. Example: Call the following functions on HTML objects.  
`position()` - applies absolute positioning to an element   
`html()`  - change the CONTENT of an element

----------------

### Handling DOM Events with Callbacks
[7.4 shiffman vid][5]  
`createButton()`  

##### callbacks  
Similar to what happens in `mousePressed()`
```
function mousePressed() {
  bgcolor = color(random(255));
}
```
but how do I associate the mousePressed function to a specific button such that when the button is pressed the button will callback to a function, (unlike the more global act of mousePressed)  
```
//in setup 
createButton("gogogog");
```  

How do we make a reference to the button? By saving a reference to that button in variable
`var button = createButton();`

Then call mousePressed on the button itself, such that when the mouse is pressed on the button, I want something (the thing I pass into the paratheses) to happen.   
**When I press the mouse on the button, I want THIS to happen**  
**When I press the mouse on the button, I want THIS to happen**  
**When I press the mouse on the button, I want THIS CALLBACK to be EXECUTED**  

`button.mousePressed(executeThisFunction)`

thus  
```
function setup(){
  button = createButton("this button here");
  button.mousePressed(changeColor);
}

function changeColor(){
  bgcolor = color(random);
}

function draw(){
  background(bgcolor);
}
```





-----------------




### DOM interaction with sliders, buttons and text inputs
[7.5 shiffman vid][7]
callback - when I select/slide/enter, I want function foo to be executed.  

##### slider
Create the slider  
`slider1 = createSlider(min, max, startingValue);`  

To get the value from the slider  
`slider1.value();`

##### text input field  
Create empty text field:  
`createInput();`  

Create text field with initialized text  
`input = createInput('type your name here');`

How do you access the text input?  The `value()` function pulls out the current value of the text input box  
`input.value();`

Such that  
`text(input.value(), 10, 10);`  

##### Control DOM element with text input field  
```
// in setup
input = createInput('type new DOM element');
nameP = createP('this is a createP paragraph');

// in draw
text(input.value(), 10, height*.8);
nameP.html(input.value());
```


----------------
### Other events and inputs  
[7.6 shiffman vid][4]  
`mouseOver()`  
`mouseOut()`  
`changed()`  
`input()`

simple callback example  
```
var button = createButton();
button.mousePressed(doThisFunction); //callback

function doThisFunction(){  
}
```





-----------------
### Basics of CSS
[7.7 shiffman vid][4]  
-----------------

## Misc
`clear()` when called in draw instead of `background()` makes the canvas transparent


---------------

[3]:http://jaylab.io/a2z-f16/wk_01-dom/01-create_html/
[4]:https://www.youtube.com/watch?v=HsDVz2_Qgow&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&index=6
[5]:https://www.youtube.com/watch?v=NcCEzzd9BGE&index=4&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX
[6]:https://www.youtube.com/watch?v=YfaJ20vXcK8&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&index=3
[7]:https://www.youtube.com/watch?v=lAtoaRz78I4&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&index=2
[8]:https://www.youtube.com/watch?v=587qclhguQg&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&index=5
[9]:https://www.youtube.com/watch?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&v=zGL8q8iQSQw