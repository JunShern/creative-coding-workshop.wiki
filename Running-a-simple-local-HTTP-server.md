_Source: [MDN web docs](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/set_up_a_local_testing_server)_

_Also refer: [p5.js wiki](https://github.com/processing/p5.js/wiki/Local-server)_

When we simply open a `.html` file using a web browser, the browser is running it as a **local file**. 

This is fine for testing simple programs, but you may find that when you want to do things like loading a local image file or `.csv` file into p5.js, the browser won't allow you to do that from a local file. This is because these methods of loading files involve **asynchronous requests** which most browsers will restrict on local files for security reasons (for more on web security, read [Website security](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Website_security)).

To get around these security restrictions, we need to use a **server** to send our files to the browser using a more secure protocol. For testing purposes, the simplest kind of server would be a local server which serves the files using a protocol called **HTTP**.

## Using Node:
1. Download the [Node.js](https://nodejs.org/en/) installer.
2. Run the installer.
3. Open up the Command Line on your machine (Windows: PowerShell, Mac: Terminal).
4. Enter the following command to use Node Package Manager (NPM) to install the `http-server` package:
```bash
npm install http-server -g
```
5. Navigate to your website's directory (See [Using the Command Line](https://github.com/JunShern/creative-coding-workshop/wiki/Using-the-Command-Line)).
6. Run the server:
```bash
http-server
```
By default, this will run the contents of the directory on a local web server on port 8080. You can go to this server by going to the URL [http://localhost:8080](http://localhost:8080) in your web browser. 

## Using Python:
1. Install [Python](https://www.python.org/).
2. Navigate to your website's directory (See Using the Command Line).
3. Run the server:
```bash
# If Python version returned above is 3.X
python -m http.server
# If Python version returned above is 2.X
python -m SimpleHTTPServer
```
By default, this will run the contents of the directory on a local web server on port 8000. You can go to this server by going to the URL [http://localhost:8080](http://localhost:8080) in your web browser. 