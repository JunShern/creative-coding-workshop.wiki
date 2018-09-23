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
Create a function `credentialsMatch` that takes as input two different `user` objects, and returns `true` if their `username` and `password` properties are the same, otherwise `false`.

```js
function credentialsMatch(user1, user2) {
  // TO-DO: compare user1 and user2, and return true or false
}
```

Example output:

```js
let user1 = {username: "junshern", password: "abc123"};
let user2 = {username: "junshern", password: "cba123"};

console.log(credentialsMatch(user1, user2));
// -> false
console.log(credentialsMatch(user1, user1));
// -> true
```

### Exercise 5.3
When object properties are created dynamically, we cannot always know which properties exist and which do not. (For a concrete example of when this might be useful, check out the next exercise!)

Use Google to find out how to check if an object's property exists or not, and complete the following function:

```js
function propertyExists(object, property) {
  if (/* TO-DO */) {
    return true;
  } else {
    return false;
  }
}
```

Expected output:

```js
let myObject = {
  name: "Hello"
}
console.log(propertyExists(myObject, "name"));
// -> true
console.log(propertyExists(myObject, "nama"));
// -> false
```

### Exercise 5.4 (Challenge)
In Week 3's [Network](https://junshern.github.io/creative-coding-workshop/week3) project, we used arrays to keep track of many balls bouncing across the screen. Because there are four properties for each ball, we used four arrays to represent this data:

```js
let xposArray = [10, 150, 70, ...];
let yposArray = [20, 40, 30, ...];
let xdirArray = [0.5, 0.3, -0.2, ...];
let ydirArray = [-0.5, 0.8, 0.1, ...];
```

However, it can be quite cumbersome to handle all these arrays especially if we have many more properties. A cleaner way to do this would be to use just a single array, and have each element in the array be an object that holds all four properties. For example, the above four arrays can be equivalently represented using:

```js
let ballArray = [
  { xpos: 10, ypos: 20, xdir: 0.5, ydir: -0.5 },
  { xpos: 150, ypos: 40, xdir: 0.3, ydir: 0.8 },
  { xpos: 70, ypos: 30, xdir: -0.2, ydir: 0.1 },
  ...
]
```

Which is easier to manage and think about, since each ball is treated individually as its own object.

Recreate Week 3's [Network](https://junshern.github.io/creative-coding-workshop/week3) project using this new array-of-objects representation. You can start with the following template:

```js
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

function calcDistance(ball1, ball2) {
  let dist = sqrt((ball1.xpos - ball2.xpos) ** 2 + (ball1.ypos - ball2.ypos) ** 2);
  return dist;
}
```

## GitHub and Hosting Your Website
1. Create an account on [GitHub](https://github.com/)
2. `New repository`: Create a new repository (make sure to check YES for "Initialize this repository with a README")
3. Make sure that your website is working locally (just open the index.html file on Chrome as usual) before proceeding to the next step.
4. `Upload files`: Upload your website files to the repository, making sure that your `index.html` file is on the top-level of your repository (not inside a sub-folder).
5. `Settings`: Scroll down to GitHub Pages, and under Source, select `master branch`.
6. Wait for your site to be published!

---

# 4. Project: [Markov Generator](https://junshern.github.io/creative-coding-workshop/week5_exercise_markov/)

This is a tough project, but so worth it! Take a peek at what we'll be creating in this exercise [HERE](https://junshern.github.io/creative-coding-workshop/week5_exercise_markov/).

Early versions of autocomplete software used something called a Markov Chain to predict sequences of text based on a previous body of training text. The idea behind a basic text-generating Markov Chain is simple. Consider the following text which can be used as training data for the Markov Chain:

```js
let trainingText = "you think you own whatever land you land on the Earth is just a dead thing you can claim but I know every rock and tree and creature has a life has a spirit has a name"
```

We can model the text by simply keeping track of each unique word along with a list of all their possible next-words. For example, by tracing the text word-by-word we can manually create an object to represent this:

```js
let markovModel = {
  "you": ["think", "own", "land", "can"],
  "think": ["you"],
  "own": ["whatever"],
  "whatever": ["land"],
  "land": ["you", "on"],
  ...
}
```

To train the Markov model, we need to write a function that returns a `markovModel` object like the one above, given an input string of text. Use the following skeleton to help you:

```js
function createModel(trainingText) {
  let markovModel = {};
  let arrayOfWords = trainingText.split(" ");
  for (let i = 0; i < arrayOfWords.length - 1; i++) {
    let word = arrayOfWords[i];
    let nextWord = arrayOfWords[i + 1];

    // If word is not an existing property of markovModel, 
    // create a new property `word` whose value is a list containing `nextWord`

    // Else, push nextWord onto the existing list of next-words
  }
  return(markovModel);
}

let trainingText = "you think you own whatever land you land on the Earth is just a dead thing you can claim but I know every rock and tree and creature has a life has a spirit has a name"
let markovModel = createModel(trainingText);
console.log(markovModel);
```

If you completed the previous step, you should now have a `markovModel` object which looks like the one we wrote out manually just now.

Now, we get to the fun part: Generating text. Generating content from a Markov model is simple; we simply start from any word in the text, and randomly transition to any of its possible next-words to generate a new(-ish) sequence of words.

For example, if we begin with `"you"`, the next-generated word is randomly chosen from any of `["think", "own", "land", "can"]`. If the chosen next-word is `"land"`, the next possible word might be `"on"`. And then the next possible word might be `"the"`. And so on, until the chain reaches a word which has no next-words or until you ask the algorithm to stop.

The entire `algorithm` thus consists of two parts:
1. Training the Markov model
2. Generating text from the Markov model

Use the following snippet to help you accomplish the text-generating part of the algorithm (note that this code needs to be inside the `setup` function because we want to use p5.js's `random` function, which only exists after setup is called):

```js
function setup() {
  let markovModel = createModel(trainingText);

  const NUM_GENERATED_WORDS = 200; // We want to generate 200 words
  let latestWord = "One"; // Start with this word, then overwrite the variable
  let generatedText = [latestWord];
  for (let i = 0; i < NUM_GENERATED_WORDS; i++) {
    let possibleNextWords = markovModel[latestWord];
    if (possibleNextWords !== undefined) {
      // TO-DO: Randomly select a new next word
      // TO-DO: Push the next word onto the generatedText array
      // TO-DO: Update latestWord to indicate the new latest word
    } else {
      break; // Exit the loop early
    }
  }
  generatedText = generatedText.join(" ");
}
```

That's all - just put together the two parts and you're done! Feel free to try out your Markov generator with different texts as training data!

Example output: [Here](https://junshern.github.io/creative-coding-workshop/week5_exercise_markov/)

# 5. Next Week: Capstone Project

Next week is our final week, and it is the culmination of everything we've learnt. We will learn a bit about how to get real data into our applications, then the remaining time of the session will be given to you, to work on a project of your own direction for the first time!

Your task: 
_Create a web project of your own choice. This can be interactive art, a game, a landing page, a data visualization page, or anything you can dream of._

Guidelines:
- To be hosted on GitHub Pages (it must be a **static site** - does not retain information between sessions)
- **Start with a small project first**, something you are confident you can easily achieve within an hour, and develop that further after you have the basics working.
- I would love to show-off your projects on the course website and/or social media, to show the world what you've accomplished in just 6 weeks! If you don't want this happening, just let me know. :) 

Datasets:
- [Open Data (Malaysia)](https://www.dosm.gov.my/v1/index.php?r=column3/accordion&menu_id=aHhRYUpWS3B4VXlYaVBOeUF0WFpWUT09)
- [Kaggle datasets](https://www.kaggle.com/datasets)

Inspiration:
- Next week's [demo](https://junshern.github.io/creative-coding-workshop/week6)
- [Explorable Explanations](https://explorabl.es/)
- [p5.js Examples](https://p5js.org/examples/)
- [The Coding Train YouTube channel](https://www.youtube.com/channel/UCvjgXvBlbQiydffZU7m1_aw)
- [Algorithmic Music Composition with p5.js](https://junshern.github.io/algorithmic-music-tutorial/)

---

# 6. Feedback
Please fill up the [feedback form](https://goo.gl/forms/haXxEKp9PKdRGRrw2) so that I can improve future sessions!