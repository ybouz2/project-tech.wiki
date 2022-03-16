I use Visual Studio Code it is small download by design and only includes the minimum number of components shared across most development workflows. Basic functionality like the editor, file management, window management, and preference settings are included. A JavaScript/TypeScript language service and Node.js debugger are also part of the base install. Most VS Code users will need to install additional components depending on their specific needs.

**The list of extenstions i use:**

# Beautify
![beautify](https://cdn.devdojo.com/images/december2021/beautify.png)

Beautify `javascript`, `JSON`, `CSS`, `Sass`, and `HTML` in Visual Studio Code.

VS Code uses js-beautify internally, but it lacks the ability to modify the style you wish to use. This extension enables running js-beautify in VS Code, AND honouring any `.jsbeautifyrc` file in the open file's path tree to load your code styling. Run with **F1** `Beautify` (to beautify a selection) or **F1** `Beautify` file.

for more information on how you can set up your styling you can visit: [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify)


# Code spell checker
![Code Spell Checker](https://miro.medium.com/max/1400/1*AC2_DxIj37ZUfSn7sXn3zQ.png)

It is basic spell checker that works well also with camelCase code.
The goal of this spell checker is to help catch common spelling errors while keeping the number of false positives low.

### Example
![Spellcheck Example](https://raw.githubusercontent.com/streetsidesoftware/vscode-spell-checker/main/images/example.gif)


# HTML Snippets
![HTML Snippets](https://miro.medium.com/max/1400/0*nM7dFaGUHEKs-hLw.png)


## Installation

1. Install Visual Studio Code 0.10.1 or higher
1. Launch Code
1. From the command palette Ctrl-Shift-P (Windows, Linux) or Cmd-Shift-P (OSX)
1. Select Install Extension
1. Type HTML-Snippets
1. Choose the extension
1. Reload Visual Studio Code

Type part of a snippet, press enter, and the snippet unfolds as you can see bellow.

### Example
![Html snippets example](https://i.imgur.com/VOhBvHb.gif)

# JavaScript (ES6) code snippets

![Javascript (ES6) snippets](https://miro.medium.com/max/1400/1*AsF3qL6xewLxyzO4egTFuA.png)

It does the same as the HTML snippet but hen for JavaScript ES6

## Supported languages (file extensions)
* JavaScript (.js)
* TypeScript (.ts)
* JavaScript React (.jsx)
* TypeScript React (.tsx)
* Html (.html)
* Vue (.vue)

more info is found here: [https://marketplace.visualstudio.com/items?itemName=xabikos.JavaScriptSnippets](JS Snippets)


# Live Server
![Live server](https://www.datocms-assets.com/15879/1632309280-live-server.png)

With liveserver you can launch a local development server with live reload feature for static & dynamic pages so you can see what you code live and see if it looks good or you need to change things.

### Example
![Live server example](https://github.com/ritwickdey/vscode-live-server/raw/HEAD/images/Screenshot/vscode-live-server-animated-demo.gif)


# Auto rename tag
![Auto rename tag](https://miro.medium.com/max/1838/1*xtSSjngmcAUDq4lXmQI2pw.png)

With this you can automatically rename paired HTML tags for example if you have a `div` and you want to change it to `section` it automatically changes the closing tag.

### Example
![auto rename example](https://github.com/formulahendry/vscode-auto-rename-tag/raw/HEAD/images/usage.gif)
