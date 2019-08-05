# Welcome to Satyrn!

Satyrn is a new way to learn JavaScript. Inspired by [Jupyter](https://jupyter.org/), Saturn provides an integrated client for reading instructional material and interactively writing and executing JavaScript. It is ideal for exploring how Node.js modules work by reading how to, then writing actual code, executing it, and observing the results.

# For students

If you are using Satyrn to learn about JavaScript, simply download the app, install it, then open any Satyrn-ready Markdown file. All Markdown files should open without problem. Some existing markdown may need adjustments to their JavaScript code sections to work effectively, mainly because they were often written without the expectation that they would be directly executed.

In the open Satyrn client, you can read the curriculum, edit the JavaScript code blocks, and execute any code block independently. Satyrn does not automatically execute any of the JavaScript code blocks, so you can review any such code before running it.

## Variables
All code blocks in a given page execute in the same isolated node.js process. This means that blocks can share data, allowing variables defined in one block to be used in another.

For example, given a first block of
```javascript
var a = 'Hello World'
```
and a second block of 
```javascript
console.log(a);
```

If you run the first block, then the second block, you'll see the string 'Hello World' printed out by the console.log function.

To reset the node context--and all the variables declared in that context--simply reload the page using "Reload" from the File menu.

## Code blocks
Markdown allows authors to specify code blocks, which normally receive custom styling to enhance readability. In Satyrn, we turn these blocks into interactive editors with the ability to not only display the code in a readable way, but also edit the code and execute it.

To edit the code in a code block, click into the code block and start typing.

To execute the code in a code block, click on the ">" arrow icon in the upper right of the code panel. You may execute each block as many times as you like.

To restore the code block to the initial source code, click on the circular arrow icon in the upper right of the code panel.

## Console
As described above, Satyrn will show any output sent to std.out in the context of the page. Currently, the output will always go to the console panel of the most recently executed code block. 

Today, that output includes the entire node.js output as if it were run interactively, including the ">" prompt and the results of functions called at the top level of the code.

It is on our roadmap to clean up this behavior a bit to separate the results, std.out, and exceptions, and remove the ">" prompt. For now, however, you will see the full unedited output from the node process.

Further along the roadmap, we hope to offer a way to send std.in input into an executing code block, but that is not possible today.

### Node Modules
Some Satyrn tutorials will come bundled with node modules, typically as a tarball or zip file that expands, including a node_modules folder and/or a package.json file.

For node_modules-based distributions, you can simply execute the code in the Markdown, which will likely use "@require" commands to load the included modules. The node_modules folder **must** either be in the same directory as the tutorial or the @require statements must have the correct path to the node_modules folder, wherever it resides. "Global" node modules--those installed with a -g flag, should also be accessible to Satyrn, but because Satyrn authors can't know what is installed on student's machines, the us of global modules is discouraged.

For package.json distributions, you will need to run "npm install" in the same directory as the markdown file. This will install a node_modules directory and the modules specified in the package.json file. At this point, your installation should be identical to one that distributed the node_modules folder directly.

# For teachers and authors
Satyn uses standard Markdown for writing and storing its tutorials, making it easy and accesible for anyone used to using Github's native formating language. Simply write your Markdown file describing how to use JavaScript for your particular topic--for example how to use a particular module, illustrating programming concepts, or demonstrating good programming techniques--and include executable JavaScript code in markdown's code blocks.

For example, the two code blocks in the student's section of this page were created with the following markdown:
```markdown
For example, given a first block of
    ```javascript
    var a = 'Hello World'
    ```
and a second block of 
    ```javascript
    console.log(a);
    ```
```
## Editing
Satyrn has a built-in editor, which can be opened by toggling the "Edit Mode" setting in the File menu. This opens the edit window where you can directly edit the markdown for the current Satyrn file.

The edits are shown as they will be rendered in the main window, as you type. You may disable the real-time rendering by toggling the "Real-time Render" checkbox in the File menu.

## Using node modules
To use node modules in your tutorials, you must first getting the node modules onto your student's machines, then simply use @require as you normally would for Node.js applications.

If you want students to use a vetted set of specific node modules, we recommend distibutign your node modules along with the Markdown file in a tarball or zip file. With this strategy, the node_modules folder should reside in the same directory as any Markdown files using the modules.

For a lighter-weight distribution, you may also provide a package.json file and instruct students to run ``npm install`` before executing the code blocks in Satyrn.

# A note on Security
It is important to note that Satyrn's code blocks execute in a node.js execution context, which has significantly higher privileges than JavaScript running in a browser. This means that Satyrn is inherently less secure than most people are used to. It can read, write, and delete files. It can run executables. It can connect over the Internet using any Internet protocols, both in-bound and out-bound. 

This is a design choice.

Every Satyrn user should understand the security implications of any code you run and you should trust the sources of any Satyrn Markdown file they use. If you don't, then don't execute the code. You won't hurt yourself by opening a Markdown file--no embedded JavaScript is executed without explicit user action--but there are limited choices for securing the code actually run when executing code blocks.

Our future roadmap includes enhanced sandboxing to prevent unexpected actions from code in Satyrn files. HOWEVER, this is not currently in place, and all users should proceed with caution.
