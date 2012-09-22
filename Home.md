## [PureMVC](http://puremvc.github.com/) [Dart](https://github.com/PureMVC/puremvc-dart-multicore-framework/wiki) Demo - Reverse Text
This simple demo shows the most common actors and collaborations found in a PureMVC application. A form allows you to enter text, click a button and have the text reversed and displayed in another text box. A check box allows you to have your text reversed continuously as you type. Finally, when the text in the input box is the same as the text after reversal, the output text box's label changes to indicate that a palindrome was detected.

* [Live Demo](http://darkstar.puremvc.org/content_header.html?url=http://puremvc.org/pages/demos/Dart/Demo_Dart_ReverseText/&desc=PureMVC%20Dart%20Demo:%20Reverse%20Text)
* [Discussion](http://forums.puremvc.org/index.php?topic=2009.0)

## Status
Production - [Version 1.5](https://github.com/PureMVC/puremvc-dart-demo-reversetext/blob/master/version.txt)

## Platforms / Technologies
* [Google Dart](http://www.dartlang.org)
* JavaScript 1.5, DOM
* [Bootstrap Base CSS](http://twitter.github.com/bootstrap/base-css.html)

## Features 
Demonstrated are how to...
* Use an MVCFacade to initialize and startup a PureMVC core.
Prepare the Model, View, and Controller regions of the PureMVC core using MVCMacroCommand and MVCSimpleCommands.
* Use an MVCMediator to forward user input from view components on to other parts of a PureMVC core for processing.
* Use business logic in a MVCSimpleCommand that both updates data in an MVCProxy and conditionally notifies an MVCMediator with information about the process.
Store data in an MVCProxy, and have the MVCProxy notify the rest of the core when that data is changed.
Have an MVCMediator show interest in certain MVCNotifications and handle them by updating its view component.
* Internet Explorer is not supported by this demo. In order to bring you a demo that shows only PureMVC and the DOM with no other interference or abstractions, we decided to support only on W3C compliant browsers.
Twitter's Bootstrap is used only for its Base CSS, to make it look pretty.