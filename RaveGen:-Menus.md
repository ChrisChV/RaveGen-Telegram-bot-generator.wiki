# Introduction
One of the most interesting thing about telegram is the menus. A menu in telegram is a group of buttons that make more easy the interaction with the bot; you can open url's, modify messages, send messages, etc.

# Inline menus

The inline menus are the ones that are in a message.

![Inline Menu](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Menus/inlinemenu.png)

You can generate this kind of menu with RaveGen in an easy way.

## Creating the menu

A menu is a matrix of buttons where the position in the matrix is the position in the menu. For example, in the figure above, the button `GitHub` is in the position (0,1) of the matrix.
A button is a tuple of strings:
```python
(button_text, query)
```

## Query
A query can be of three types:

### Command queries:
This query call a function that has been marked with [`@Command` decorator](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/wiki/RageGen:-Modules#command-handler). The query has the follow structure:
```python
"command::<command_to_call>"
"command::<command_to_call>, args::<argument>"
```
A example of a button:
```python
('Hello', "command::caps, args::Hello World")
```
When you press the Hello button, the bot is going to call the command `/caps` with the argument `Hello World`

### Url queries:
This query opens a url in the default web browser. The query has the follow structure:
```python
"url::<url_to_call>"
```
A example of a button:
```python
('GitHub', "url::https://github.com/ChrisChV")
```
When you press the GitHub button, the bot is going to open the url https://github.com/ChrisChV.

### Rave Function queries:
This query call a function that has been marked with [`@RaveFunction` decorator](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/wiki/RaveGen:-Rave-Functions). The command has the follow structure:
```python
"function::<function_to_call>"
"function::<function_to_call> <name_of_param>::<value> <...>::<...>"
```
You can write a lot of parameters. A example of a button:
```python
('Test me', "function::funcTest, message::Test:, num::10")
```
When you press the Test me button, the bot is going to call the Rave Function `funcTest` with the parameters `message = "Test"` and `num = "10"`

## Menu

With the examples above, you can create the follow menu:

```python
menu = [[('Hello', "command::caps, args::Hello World"), ('GitHub', "url::https://github.com/ChrisChV")],
 [('Test me', 'function::funcTest, message::Test:, num::10')]]
```

## Message

You must be return the menu next to the message:

```python
return "This is a test of buttons:", menu
```
The final function is as follow:
```python
from ravegen import *

@RaveGen
@Command
def buttons(message):
    menu = [[('Hello', "command::caps, args::Hello World"), ('GitHub', "url::https://github.com/ChrisChV")],
 [('Test me', 'function::funcTest, message::Test:, num::10')]]
    return "This is a test of buttons:", menu
```

You can generate this module with the command `ravegen init -m`