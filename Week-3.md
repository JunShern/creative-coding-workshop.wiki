# 1. Introduction
![javascript-gif](https://cdn-images-1.medium.com/max/2000/1*OF0xEMkWBv-69zvmNs6RDQ.gif)
_(Image source: https://hackernoon.com/12-amazing-javascript-shorthand-techniques-fef16cdbc7fe)_

## Recap: Last Week
- Variable types
- Logical operations

---

# 2. Development Environment

## New Shortcuts
- Look at `Format Document`!!! (See [Keyboard Shortcuts](https://github.com/JunShern/creative-coding-workshop/wiki/Keyboard-Shortcuts) for more)

---

# 3. Main Content

If necessary, download the files from the [p5.js website](https://p5js.org/download/)

Also useful: The [p5.js documentation](https://p5js.org/reference/)

## [Loops](https://javascript.info/while-for)
- `while` loop
```javascript
let i = 0;
while (i < 10) {
  console.log(i);
  i++; // Shorthand for i = i + 1
}
```
- `for` loop
```javascript
for (let i = 0; i < 10; i++) {
  console.log(i);
}
```

### Exercise

Write a for-loop that counts from 0 to 99, printing each number to the console.

Expected output:
```
0
1
2
3
4
/// And so on...
```

### Exercise
Write a for-loop that counts from 100 to 1, printing each number to the console and stating whether the number is an even number or an odd number.

Expected output:
```
100
even
99
odd
98
even
97
odd
/// And so on...
```

### Exercise (Challenge)

![checkerboard](https://raw.githubusercontent.com/JunShern/creative-coding-workshop/master/week3_exercise_loops/checkerboard.png)

Write a program that uses nested for-loops to produce the above pattern. Nested for-loops are for-loops that sit inside one another, _for_ example:

```javascript
for (let i = 0; i < 5; i++) {
  for (let j = 0; j < 5; j++) {
    console.log(i, j);
  }
}
```

## [Arrays](https://javascript.info/array)
```javascript
let myArray = [15, "Jun Shern", true, -0.327];
```
- Used to store lists of values
- Index notation, start counting from 0 (eg. `arr[0]`)
- Array.length
- Array.push(newElement)

### Exercise
Count the number of times the number "3" appears in the following array:

```javascript
let arr = [7, 3, 1, 9, 9, 9, 0, 2, 5, 7, 9, 0, 3, 8, 6, 7, 1, 2, 1, 7, 4, 1, 4, 2, 6, 3, 2, 1, 2, 9, 2, 7, 2, 2, 1, 0, 9, 5, 3, 3, 9, 1, 2, 2, 6, 6, 3, 8, 5, 3, 3, 2, 7, 9, 9, 2, 1, 7, 8, 9, 6, 10, 9, 7, 7, 6, 7, 10, 9, 1, 5, 3, 0, 6, 5, 8, 2, 7, 9, 5, 1, 1, 1, 9, 6, 3, 10, 9, 0, 2, 5, 6, 1, 4, 1, 2, 4, 3, 7, 3];
```

Expected answer:
```
11
```

### Exercise
Using the same array as before, increment all numbers in the array by 1, and then count the number of odd numbers.

Expected answer:
```
40
```

### Exercise
- Create an array containing all multiples of 3 below 1000.

Expected answer:
```
[3, 6, 9, 12, 15, 18, 21, 24, 27, ..., 996, 999]
```

### Exercise
- Create an array called `xposArray`, containing `NUM_BALLS` numbers between (0, width).
- Create an array called `yposArray`, containing `NUM_BALLS` numbers between (0, height).
- For every pair of coordinates, draw an ellipse
- For every pair of coordinates, add a random number between (-5, 5) to the coordinates

You can use the following template:

```javascript
const NUM_BALLS = 100;
let xposArray = [];
let yposArray = [];

function setup() {
  createCanvas(windowWidth, windowHeight);
  // Populate arrays
  // DO SOMETHING HERE
}

function draw() {
  background(30, 10);
  fill(255);
  // For every pair of coordinates, draw an ellipse
  // DO SOMETHING HERE

  // For every pair of coordinates, add a random number between (-5, 5) to the coordinates
  // DO SOMETHING HERE
}
```

Expected output: [Here](https://junshern.github.io/creative-coding-workshop/week3_exercise_arrays/)

## [Functions](https://javascript.info/function-basics)
- Input: Parameters / Arguments
- Output: The `return` keyword
- Good use of functions and good names of functions make code readable without needing comments!

```javascript
// We make functions that do useful things for us
function fillRandom() {
  fill(random(255), random(255), random(255));
  return // No need to return anything
}
```

### Exercise
Create a function that 
```
function fillRandom() {
  fill(random(255), random(255), random(255));
  return // No need to return anything
}
```

### Exercise 3.1
![distance](http://1.bp.blogspot.com/-avaaWbuytnQ/Tat50Ml6b8I/AAAAAAAAAE0/xWsqdnhTF74/s1600/distance+formula2.jpg)
_(Image source: http://mymatheureka.blogspot.com/2011/04/distance-formularevealed.html)_

Write a function that calculates the distance between two 2D points. Start with the following template:

```javascript
function calcDistance(x1, y1, x2, y2) {
  return 0 // This is wrong, change this!
}
```

Check the correctness of your distance function by running it in the developer console, eg.
```javascript
calcDistance(0, 3, 4, 0)
// Expected answer: 5
```

---

# 4. Project: 

---

# 5. Feedback
Please fill up the [feedback form](https://goo.gl/forms/haXxEKp9PKdRGRrw2) so that I can improve future sessions!