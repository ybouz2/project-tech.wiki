# What is Progressive Enhancement?

Progressive enhancement is a design philosophy that provides a baseline of essential content and functionality to as many users as possible, while delivering the best possible experience only to users of the most modern browsers that can run all the required code.

The word progressive in progressive enhancement means creating a design that achieves a simpler-but-still-usable experience for users of older browsers and devices with limited capabilities, while at the same time being a design that progresses the user experience up to a more-compelling, fully-featured experience for users of newer browsers and devices with richer capabilities. [- MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)

# Some examples

## Web Fonts

Web fonts are amazing and beautiful, but when the user is on a slow network with a heavy site, they surely degrades the user experience. Even in this situation, System font should be used as the fallback to render content and can be changed to a web font as and when they are loaded.

## Initial HTML
Sites are loaded with script. When these scripts are responsible for initial content display, your user will be seeing the blank page on the browser or device when something went wrong with scripts or when the user is on the slow network.

It’s good to consider loading initial content from HTML to provide a better user experience, rather than completely relying on scripts which need to load in.

## Feature Check
When using a feature which is not supported based on different browsers or devices, always check if the feature is available in the browser before using it in your JavaScript.





![Progressive enhencement](https://github.com/ybouz2/project-tech/blob/main/images/progressive.gif)