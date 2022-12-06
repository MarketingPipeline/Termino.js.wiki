## Getting Started


> Note: this is a first **(v1.0.0 release)** - there is little to NO documentation. This project needs contributors like you to help improve documentation, usage & more!

To start using Termino.js in your web page / HTML page. Define an HTML div tag where the terminal will be contained with a class or ID, as well a ```input``` tag with the class name ```termino-input``` for the terminal input. As well, a  HTML tag (preferably ```code```) with the class name ```termino-console``` for the terminal output. Then create a new terminal instance and convert the DOM element into a live terminal like the example below. 

```html
<!doctype html>
  <html>
    <head>
    <title>Termino.js Basic Example</title>
    </head>
    <body>
      <div id="terminal">
      <pre><code class="termino-console"></code></pre>
      <textarea class="termino-input" rows="1" wrap="hard"></textarea>
      </div>
      <script type="module">
        import {Termino} from 'https://cdn.jsdelivr.net/gh/MarketingPipeline/Termino.js@v1.0.0/dist/termino.min.js';
        let term= Termino(document.getElementById("terminal"))
        term.echo("Hello world from https://github.com/MarketingPipeline")
      </script>
    </body>
  </html>
```

<!--------------
### Importing

The recommended way to load Termino.js is via the ES6 module syntax:

```javascript
import { Termino } from 'termino';
```
------------>


If you want use another class name instead of ```termino-input``` & ```termino-console```, see [Settings](https://github.com/MarketingPipeline/Termino.js/wiki/Documentation#settings)



## Settings

These are all the default settings for Termino.js 


```
      allow_scroll: true, // allow scroll up & down on terminal 
      prompt: "> ", // default prompt
      command_key: 13, // default command key
      terminal_killed_placeholder: "TERMINAL DISABLED", // default terminal input placeholder when kill. 
      terminal_output: ".termino-console", // default output query selector
      terminal_input: ".termino-input", // default input query selector
      disable_terminal_input: false // disable any user commands / inputs. --- Useful for making terminal animations etc! 
```



You can over-ride these settings by simply passing your custom settings to your Termino.js instance like so - 


```js

    let YOUR_CUSTOM_SETTINGS = {
      allow_scroll: false, // disable scroll up & down on terminal 
      prompt: ">> ", // custom prompt
      command_key: 18, // custom command key
      terminal_killed_placeholder: "CUSTOM DISABLED PLACEHOLDER", // custom terminal input placeholder when kill. 
      terminal_output: ".termino-custom-console", // custom output query selector
      terminal_input: ".termino--custom-input", // custom input query selector
      disable_terminal_input: true // disable any user commands / inputs. --- Useful for making terminal animations etc! 
    }

Termino(terminalSelector, null, YOUR_CUSTOM_SETTINGS) 
```


You can also change the default scroll up & down keys - see [key-codes](https://github.com/MarketingPipeline/Termino.js/wiki/Documentation#keycodes)





## Keycodes 

> Note: To change the default "command" key see - [Settings](https://github.com/MarketingPipeline/Termino.js/wiki/Documentation#settings).

These are the default key codes for a Termino.js instance. 
 
```js
     [{
      "id": "SCROLL_UP_KEY", /// DEFAULT SCROLL UP KEY - "SCROLL_UP_KEY" ID NAME IS REQUIRED. 
      "key_code": 38
     // "function": example() // you can add your own custom function to the scroll up button if needed! 
    }, {
      "id": "SCROLL_DOWN_KEY", // DFEAULT SCROLL DOWN KEY - "SCROLL_DOWN_KEY" ID NAME IS REQUIRED. 
      "key_code": 40
    // "function": example() // you can add your own custom function to the scroll down button if needed! 
    }];
```
    
 You can pass your own keycodes & functions to execute in a Termino.js instance like the example below - 
 
 
 ```js
     /// CUSTOM TERMINAL KEY CODES  
    let YOUR_CUSTOM_KEYCODES = [{
      "id": "CLEAR_TERM", // DESCRIBE YOUR KEY CODE FUNCTION BUTTON (OPTIONAL)
      "function": "termClear()", // FUNCTION TO EXECUTE ON BUTTON
      "key_code": 46 // KEYCODE FOR BUTTON
    }, {
      "id": "SCROLL_UP_KEY", /// CUSTOM SCROLL UP KEY - "SCROLL_UP_KEY" ID NAME IS REQUIRED. 
      "key_code": 12,
     // "function": example() // you can add your own custom function to the scroll up button if needed! 
    }, {
      "id": "SCROLL_DOWN_KEY", // CUSTOM SCROLL DOWN KEY - "SCROLL_DOWN_KEY" ID NAME IS REQUIRED. 
      "key_code": 15,
    // "function": example() // you can add your own custom function to the scroll down button if needed! 
    }];
    
    /// YOUR TERMINAL / TERMINO INSTANCE WITH CUSTOM KEYCODES
    let term= Termino(document.getElementById("YOUR_TERMINAL"), YOUR_CUSTOM_KEYCODES)
```


## Add Your Own Commands

> Note: To add your own commands to execute via KeyCodes / Keyboard Buttons see - [keycodes](https://github.com/MarketingPipeline/Termino.js/wiki/Documentation#keycodes).


You can add your own commands to a Termino.js instance example below - 


```js
// Termino.js - Terminal App Demo (Basic)

  
// initialize a Terminal via Termino.js   
let term2= Termino(document.getElementById("Example_Terminal_2"))



function print_hello_world(){
  term2.output("hello world")
}

async function add_numbers(){
  let number1  = await term2.input("First number to add")
  let number2  = await term2.input("Second number to add")
  term2.output(Number(number1) + Number(number2))
}


async function basicTerminalApp(){
term2.output(`1. Print Hello Wolrd
2. Add Two Numbers
3. Exit`) 

    // call Termino.js /  your terminal for inital input
let termvalue = await term2.input("What would you like to do?") 

if(termvalue === "1"){
  print_hello_world() // example of running your own custom function
}
  
if(termvalue === "2"){
add_numbers() // example of running your own custom function
}  
  
if(termvalue === "3"){
  term2.output("You chose option 3, exiting terminal")
  await term2.delay(2000)
  term2.kill() // exit terminal
} 
  
if(termvalue != "1" && termvalue != "2" && termvalue != "3"){
  term2.output("Invalid choice")
}    
  
  // after called  - repeat function again (if not exit menu)
 if(termvalue != "3"){
 ////  NOTE TO DEV!: To repeat / loop the terminal inputs - you need to loop your Termino.js instance / function. 
  setTimeout(basicTerminalApp, termvalue)
 }
 
}

basicTerminalApp()
```

See also the Termino.js default commands that include (delay, input & etc) - [Termino Functions](https://github.com/MarketingPipeline/Termino.js/wiki/Documentation#termino-functions) 


## Termino Functions

These are the functions you can call via the Termino.js API 



        // DEFAULT TERMINO FUNCTIONS FOR DEVELOPER USAGE
        echo: termEcho, // ECHO MESSAGE TO TERM WITH CAROT
        output: termOutput, // ECHO MESSAGE TO TERM WITHOUT CAROT
        clear: termClear, // CLEAR THE TERMINAL
        delay: delay, // DELAY FUNCTION BY X VALUE OF SECONDS
        disable_input: termDisable, // DISABLE TERMINAL INPUT
        enable_input: termEnable, // ENABLE TERMINAL INPUT
        input: ask, // ASK USER QUESTION & RETURN VALUE - AWAIT BASED / PROMISED BASED VALUE
        scroll_to_bottom: scrollTerminalToBottom, // SCROLL TERMINAL TO THE BOTTOM
        scroll_to_top: scrollTerminalToTop, // SCROLL TERMINAL TO TOP
        add_element: addElementWithID, // ADD HTML ELEMENT WITH ID TO TERMINAL,
        remove_element: removeElementWithID, // REMOVE HTML ELEMENT WITH ID TO TERMINAL,
        kill: termKill, // KILL THE TERMIMAL - IE.. SET INPUT TO DISABLED & CLEAR THE TERMINAL.
      
        
        
        
Example of usage below - 

```js
// YOUR TERMINO INSTANCE
let term = Termino(document.getElementById("Example_Terminal"))

term.echo("hello world")
```

