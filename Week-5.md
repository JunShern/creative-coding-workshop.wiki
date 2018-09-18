# 1. Introduction
![javascript-gif](https://cdn-images-1.medium.com/max/2000/1*OF0xEMkWBv-69zvmNs6RDQ.gif)
_(Image source: https://hackernoon.com/12-amazing-javascript-shorthand-techniques-fef16cdbc7fe)_

---

# 2. Main Content

## Functions
See [Week 3: Functions](https://github.com/JunShern/creative-coding-workshop/wiki/Week-3#functions).

## [Objects](https://javascript.info/object)
- Objects are collections of JavaScript primitives, similar to arrays but instead of being indexed by number/order, objects are indexed by **key**.

```javascript
let person = {
  name: "Elvis Presley",
  birthdate: "08/01/1935",
  height: 182
}
```

- After creating the object, we can access its items by indexing it in one of two equivalent ways:

```javascript
console.log(person["name"]); // Similar to array indexing
// Expected output: Elvis Presley

console.log(person.height); // A shorter alternative
// Expected output: 182
```

- We can also create an empty object and add properties to it incrementally, instead of creating all properties in one go:

```js
let country = {};
country.name = "Malaysia";
country["population"] = 31.19; // million
country.totalArea = 330803; // sq km
```

### Exercise 5.1
Create an empty object called `user`, and use the JavaScript `prompt` function (if you don't know how to use this, Google it!) to prompt a user for a `username` and `password`. Store the username and password as properties in the `user` object.

Example output:

```js
console.log(user);
// {username: "junshern", password: "12345678"}
```

### Exercise 5.2
Create a function `checkMatching` that compares two different `user` objects to see if their `username` and `password` properties are the same. If 

Example output:

```js
let user1 = {username: "junshern", password: "abc123"};
let user2 = {username: "

if (
```

### Exercise 5.3
In Week 3's challenge, we used arrays to handle 

Because we need to keep track of four properties for each ball, we used four arrays to represent this data:

```
let xposArray = [10, 150, 70, ...];
let yposArray = [20, 40, 30, ...];
let xdirArray = [0.5, 0.3, -0.2, ...];
let ydirArray = [-0.5, 0.8, 0.1, ...];
```

However, this can get quite cumbersome to handle especially if we have many more properties. A cleaner way to do this would be to use just a single array, and have each element in the array be an object that holds all four properties. For example, the above four arrays can be equivalently represented using:

```javascript
let ballArray = [
  { xpos: 10, ypos: 20, xdir: 0.5, ydir: -0.5 },
  { xpos: 150, ypos: 40, xdir: 0.3, ydir: 0.8 },
  { xpos: 70, ypos: 30, xdir: -0.2, ydir: 0.1 },
  ...
]
```

Which is easier to manage and think about, since it separates each ball individually as its own object.

Recreate [Week 3's Network challenge](https://junshern.github.io/creative-coding-workshop/week3) using this new array-of-objects representation:

```javascript
const NUM_DOTS = 100;
const LINK_THRESHOLD = 200;
let ballArray = [];

function setup() {
  createCanvas(windowWidth, windowHeight);
  // Populate all arrays
  for (let i = 0; i < NUM_DOTS; i++) {
    ball = {
      // TO-DO
      // xpos: A random x-location (0, width)
      // ypos: A random y-location (0, height)
      // xdir: A random x-direction (-1, 1)
      // ydir: A random y-direction (-1, 1)
    };
    ballArray.push(ball);
  }
}

function draw() {
  background(30);
  // For each ball
  for (let i = 0; i < ballArray.length; i++) {
    // TO-DO: For all other balls, 
    // calculate the distance between this ball and the other ball
    // If the distance is closer than LINK_THRESHOLD,
    // draw a line between both balls
    
    // TO-DO: Update position of this ball

    // TO-DO: If the ball has hit the borders, bounce
  }
}

function calcDistance(x1, y1, x2, y2) {
  let dist = sqrt((x1 - x2) ** 2 + (y1 - y2) ** 2);
  return dist;
}
```

### Exercise 5.2
When object properties are created dynamically, we cannot always know which properties exist and which do not.

Use Google to find out how to check if an object's property exists or not.

### Exercise 5.3
Early versions of autocomplete software used something called a Markov Chain to 

Start with the following code:

```javascript
```

## GitHub and Hosting Your Website

---

# 4. Project: [Preparation: Capstone Project](https://junshern.github.io/creative-coding-workshop/week5)

Inspiration:
- [p5.js Examples](https://p5js.org/examples/)
- [Explorable Explanations](https://explorabl.es/)

---

# 5. Feedback
Please fill up the [feedback form](https://goo.gl/forms/haXxEKp9PKdRGRrw2) so that I can improve future sessions!