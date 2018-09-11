# 1. Introduction
![javascript-gif](https://cdn-images-1.medium.com/max/2000/1*OF0xEMkWBv-69zvmNs6RDQ.gif)
_(Image source: https://hackernoon.com/12-amazing-javascript-shorthand-techniques-fef16cdbc7fe)_

## Recap: Last Week
- Variable types
- Logical operations

---

# 2. Development Environment

## Websites: Beneath The Surface
- `Right-click > View Source`
- `Right-click > Inspect`

---

# 3. Main Content

## [HTML (Hypertext Markup Language)](http://htmldog.com/guides/html/beginner/)
- HTML is **not a programming language**. It is a **markup language**. It is simply a well-formatted document containing your website's **content** that web browsers know how to read, but HTML does not make calculations, perform logic, or any of the usual things that a programming language does.
- Everything in HTML comes in `tag`s, which looks something like:
```html
<p>This is a paragraph, denoted by the paragraph tag name "p".</p>
```
- The purpose of using tags is to **label content** so that the browser knows what to do with each piece of content. For example, page headers are given header `<h1>` tags and paragraphs are given paragraph `<p>` tags. To build a website, we essentially write out all the content we want to display in tags, and the browser renders the content according to their respective tags.
- Syntax: HTML tags normally come in pairs of opening `<tag>` and closing `</tag>` tags! (There are special exceptions, like the `<img>` tags and `<!--Comments-->`)
- HTML tags can also have additional **attributes**, which set additional properties or information about that particular element. For example, we can assign tags an **ID**, which will be useful later when we want to use JavaScript or CSS to interact with that particular element.

```html
<div id="main-content">
...
</div>
```

- [Cheatsheet](http://www.simplehtmlguide.com/cheatsheet.php)

### Exercise 4.1
Create a new `index.html` file on your computer and paste the following code in! Open the file in Chrome to see your first (local) website!

```html
<!DOCTYPE html>
<html>

<head>
  <title>Page Title</title>
</head>

<body>
  <h1>My First Heading</h1>
  <p>My first paragraph.</p>
  <!-- This is a HTML comment -->
</body>

</html>
```

### Exercise 4.2
Use Google to find out how to add a text link (like [this](https://en.wikipedia.org/wiki/Special:Random)) to redirect a user to a different website. Try it out on the same file as before.

### Exercise 4.3 (Challenge)
![doge-sunglasses](https://ih0.redbubble.net/image.407032251.6292/ap,550x550,12x12,1,transparent,t.u2.png)

Save the above image (or any other image you want to use) to the same folder as your `index.html`, and use Google to find out how to add the picture to your website.

Expected output: [Here](https://junshern.github.io/creative-coding-workshop/week4_exercise_html/)

## HTML + JavaScript
- We can add a JavaScript program that runs every time our website loads by **including** the JavaScript file through the HTML code. 
- You need to make sure that the **relative path** from your `index.html` to your JavaScript file is correct; the easiest way to do this is to just put them inside the same folder.

```html
<!-- This should go inside your "head" section -->
<script src="myProgram.js"></script>
```

### Exercise 4.4
Add a JavaScript program to your website which delivers a popup message to the user every time the site loads. You can use the following JavaScript function to create a popup message:

```javascript
alert("Hello!");
```

Example output: [Here](https://junshern.github.io/creative-coding-workshop/week4_exercise_alert)

### Exercise 4.5
Similarly, we can add a p5.js sketch to our website by including the `sketch.js` file. However, p5.js sketches **depend** on the p5.js source files, which we need to include before including `sketch.js`.

Add the p5.js source file (`p5.min.js`) and your own `sketch.js` to the website.

Example HTML `<head>` section:
```html
<head>
  <script src="p5.min.js"></script>
  <script src="sketch.js"></script>
  <title>My Website Title</title>
</head>
```

## HTML + JavaScript + [CSS (Cascading Style Sheets)](http://www.htmldog.com/guides/css/beginner/)
- Like HTML, CSS is not a programming language. CSS is simply a set of rules we declare, to tell the browser how we want our website to look.
- To change the appearance of an element on our website, we need two things: 
  - A `selector`: Tells the browser which elements we want to change the style of. Selectors can be based on either:
    - Tag names: `div { ... }`
    - Class names: `.brown-div { ... }`
    - ID names: `#unique-div { ... }`
  - A `property: value` pair: Tells the browser which property we want to change, and what value to change it to.
- For example, the following CSS rule sets the background color of the `<body>` element to green:
```css
body {
  background-color: green;
}
```
- How to add an external CSS file:

```html
<!-- This should go inside your "head" section -->
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

### Exercise 4.6
Developer Tools are meant to allow developers to test out small changes before making a permanent change to their website. We can thus use these tools to make (temporary) changes to any website we want.

Use the Chrome Developer Tools (Inspect) to change the background color of a [random Wikipedia article](https://en.wikipedia.org/wiki/Special:Random).

Example output:

![wiki_recolored](https://raw.githubusercontent.com/JunShern/creative-coding-workshop/master/week4/wiki_recolored.png)

### Exercise 4.7
Start with the HTML file given below, and create a `style.css` file which applies CSS selectors and properties to 
- Set the body background color to black
- Set the body font color to white
- Set the body font family to sans-serif
- Set the link color to pink

```html
<!DOCTYPE html>
<html>

<head>
  <script src="p5.min.js"></script>
  <script src="sketch.js"></script>
  <link rel="stylesheet" href="style.css">
  <title>Vegemitewebsite</title>
</head>

<body>
  <div class="content">
    <h1>My Catsite</h1>

    <p>Kitty kitty where is my slave? Lies down catch mouse and gave it as a present go into a room to decide you
      didn't want to be in there anyway.</p>

    <p>Eats owners hair then claws head fight an alligator and win hiss and stare at nothing then run suddenly away
      leave fur on owners clothes for stare out the window so find something else more interesting, and walk on car
      leaving trail of paw prints on hood and windshield. Kitten is playing with dead mouse more napping, more napping
      all the napping is exhausting scream at teh bath.

    </p>

    <h2>About</h2>
    <p>Peer out window, chatter at birds, lure them to mouth lick left leg for ninety minutes, still dirty eat owner's
      food but spend six hours per day washing, but still have a crusty butthole. Grab pompom in mouth and put in water
      dish litter kitter kitty litty little kitten big roar roar feed me yet man running from cops stops to pet cats,
      goes to jail and i show my fluffy belly but it's a trap! if you pet it i will tear up your hand.</p>

    <p>Then cats take over the world hunt anything that moves, but licks your face. </p>

    <hr> <!-- This is a horizontal line -->

    <p><em>Text generated by <a href="http://www.catipsum.com/">CatIpsum</a></em></p>
  </div>

</body>

</html>
```

### Exercise 4.8
Continue editing the website, applying the following properties (in addition to the previous ones) and observing what each of the properties do.

For the body:
```
margin: 0;
padding: 0;
overflow-x: hidden;
```

For the content div:
```
margin-left: 5em;
max-width: 480px;
padding: 2em;
background-color: rgba(20,20,20,0.8);
```

### Exercise 4.9
Finally, we want to position the canvas containing our p5.js sketch _behind_ the content div, instead of below it. We can do that by applying the following properties to the canvas which _fixes_ its position at the top of the window, and pushes it into the background:

```
position: fixed;
top: 0;
z-index: -1;
```

Expected output: [Here](https://junshern.github.io/creative-coding-workshop/week4_exercise_css)

---

# 4. Project: [Your Own Website](https://junshern.github.io/creative-coding-workshop/week4)

Create a [GitHub](https://github.com/) account and host your website on [GitHub Pages](https://pages.github.com/)!

---

# 5. Feedback
Please fill up the [feedback form](https://goo.gl/forms/haXxEKp9PKdRGRrw2) so that I can improve future sessions!