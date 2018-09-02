# 1. Introduction
![javascript-gif](https://cdn-images-1.medium.com/max/2000/1*OF0xEMkWBv-69zvmNs6RDQ.gif)
_(Image source: https://hackernoon.com/12-amazing-javascript-shorthand-techniques-fef16cdbc7fe)_

## Overview
Take a peek at the overall structure of this course [here](https://github.com/JunShern/creative-coding-workshop/wiki)!

---

# 2. Development Environment
![chrome-dev-tools](https://developers.google.com/web/tools/chrome-devtools/console/images/message-stacking.png)
_(Image source: https://developers.google.com/web/tools/chrome-devtools/console/)_

- Editor: Visual Studio Code
- JavaScript engine: Chrome "V8" ([more info](https://javascript.info/intro))

## Before we start
- Quick note on organizing content: files, folders, libraries, directory structure

## Quick Primer: Shortcuts
It's important (and empowering) to be on top of your tools! See [Keyboard Shortcuts](https://github.com/JunShern/creative-coding-workshop/wiki/Keyboard-Shortcuts).

## Developer Console
- Open Chrome, right-click on any page and "Inspect", go to the "Console" tab. (Shortcut is `Ctrl+Shift+J`)
- Used for debugging with console.log
- Can set global variables (testing)

---

# 3. Main Content
![code](http://mediad.publicbroadcasting.net/p/wamc/files/styles/x_large/public/201612/code.jpg)
_(Image source: http://www.wamc.org/post/jesse-feiler-writing-code)_

If necessary, download the files from the [p5.js website](https://p5js.org/download/)

Also useful: The [p5.js documentation](https://p5js.org/reference/)

## [Syntax](https://javascript.info/coding-style)
- Round braces (), curly brackets {}, square brackets []
- Semicolons
- Indentation with tabs and spaces
- Remember to use comments
- Always keep your code TIDY! (see shortcut for "Format Document" in [Keyboard Shortcuts](https://github.com/JunShern/creative-coding-workshop/wiki/Keyboard-Shortcuts))

## [Variables](https://javascript.info/variables)
- Declaring variables with `let` and `const` (also, why we don't use `var`)
- Variable scope
- Investigating [types](https://javascript.info/types) using `typeof`
  - Number (includes Infinity, NaN)
  - String (double quotes, single quotes, and backticks)
  - Boolean
  - Null
  - Undefined
  - Object

### Exercise 2.1
Open the developer console and try to create one variable for each of the [types](https://javascript.info/types) that we have seen.

Example:
```javascript
let numVar = 30;
typeof numVar
// Expected output: Number
```

### Exercise 2.2

```javascript
function setup() {
  createCanvas(500, 500);
  let xpos = width / 2;
  let ypos = height / 2;
}

function draw() {
  ellipse(xpos, ypos, 50, 50);
}
```

The program above gives an error due to problems with [variable scoping](https://www.w3schools.com/js/js_scope.asp). Variables initialized inside a pair of curly braces `{ let num = 15; }` only exist within the **local scope** of those curly braces. To make variables accessible everywhere, we can create **global variables** which are initialized outside any functions:

```javascript
let xpos = width / 2;
let ypos = height / 2;

function setup() {
  createCanvas(500, 500);
}

function draw() {
  ellipse(xpos, ypos, 50, 50);
}
```

However, this still gives us an error because the p5.js variables `width` and `height` do not have any value until the canvas is created, which happens in `setup()`. So, we need to **initialize** the variables globally, then **assign** their values locally.

Complete the following piece of code by assigning the variables inside of setup:

```javascript
// Initialize variables
let xpos;
let ypos;

function setup() {
  createCanvas(500, 500);
  // Assign values to xpos and ypos
  // TO-DO
}

function draw() {
  ellipse(xpos, ypos, 50, 50);
}
```

## [Conditions](https://javascript.info/ifelse) and [Logic](https://javascript.info/logical-operators)
- If and Else
- Comparison operators `===`, `!==`, `<`, `>`, `<=`, `>=`
- Logical operators `||` (OR) and `&&` (AND)

### Exercise 2.3

Read the following program, and try to guess what it does.

```javascript
yourName = prompt("What is your name?");
if (yourName === "Balrog") {
  console.log("YOU SHALL NOT PASS!");
} else if (yourName === "Frodo" || yourName === "Sam") {
  console.log("Pass quickly, halfling!");
} else {
  console.log("Who are you?");
}
```

Once you are ready, copy and paste the program into the developer console and answer the question such that you are allowed to pass ("Pass quickly, halfling!").

### Exercise 2.4
The following program checks whether a given number, `num`, is larger than 10.

```javascript
let num = 100;
let condition = (num > 10);
if (condition) {
  console.log("The condition is true.");
} else {
  console.log("The condition is false.");
}
```

Modify the boolean variable `condition` such that the condition is true when `num` is both greater than 10 AND smaller than 50.

### Exercise 2.5
The following program animates a ball starting in the middle of the canvas, moving it towards the right of the screen until it leaves our view.

```javascript
let xpos;
let ypos;

function setup() {
  createCanvas(windowWidth, windowHeight);
  xpos = width / 2;
  ypos = height / 2;
}

function draw() {
  background(0);
  ellipse(xpos, ypos, 100, 100);
  // Move the ball towards the right
  xpos = xpos + 5;
}
```

Add a conditional statement (if statement) which checks whether the x-position `xpos` of the ball is greater than the width of the canvas. If the condition is true, reset the ball's position by setting `xpos` to 0.

Expected output: [Here](https://junshern.github.io/creative-coding-workshop/week2_exercise_conditionals/)

# 4. Project: Pong
![pong](https://teachingkidstocode.io/wp-content/uploads/2017/08/Pong-1920x1200-31.jpg)
_(Image source: https://teachingkidstocode.io/sphero-pong/)_

Begin with the following template, and edit the two lines defining `xOutOfBounds` and `yOutOfBounds` such that the ball bounces on all edges of the window, never leaving the screen.

```javascript
let xpos;
let ypos;
let xdir = 5;
let ydir = 5;

function setup() {
  createCanvas(windowWidth, windowHeight);
  xpos = width / 2;
  ypos = height / 2;
}

function draw() {
  background(0);
  ellipse(xpos, ypos, 100, 100);
  // Move the ball
  xpos = xpos + xdir;
  ypos = ypos + ydir;
  
  // Change x-direction if the ball hits the left or right boundaries
  let xOutOfBounds = false; // TO-DO: Change this!
  if (xOutOfBounds) {
	xdir = -xdir;
  }

  // Change y-direction if the ball hits the left or right boundaries
  let yOutOfBounds = false; // TO-DO: Change this!
  if (yOutOfBounds) {
	ydir = -ydir;
  }
}
```

Once that's done, you can try adding more elements to the program to replicate the gameplay of the classic Pong game! Some ideas:

- Add a paddle (see [rect](https://p5js.org/reference/#/p5/rect)) controlled by mouse position, which the ball bounces against
- Create a variable to keep track of the score, updating it when the ball hits against particular walls and display that score on the screen

See this week's [demo](https://junshern.github.io/creative-coding-workshop/week2.html) for inspiration!

# 5. Feedback
Please fill up the [feedback form](https://goo.gl/forms/haXxEKp9PKdRGRrw2) so that I can improve future sessions!