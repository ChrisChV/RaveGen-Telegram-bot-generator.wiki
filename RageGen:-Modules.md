# Introduction

The bots on Telegram are chats that automatically response to certain commands (/start, /caps, /other, etc), to specific types of messages (text, images, stickers, etc) or menus. This responses are separated functions that do something depending of the command or message. In a Rave project, this functions are called modules.

# Handler
On [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot), a [Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.handler.html) is a function that response to commands and messages. At the moment, RaveGen supports the follow Handlers:

- [Command Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.commandhandler.html): With and without arguments. Function that response to commands.
- [Message Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.messagehandler.html): Only with the Text Filter. Function that response to messages.
- Error Handler: Function that response to errors.
- [Callback Query Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.callbackqueryhandler.html): Function that response to callback queries.

# Modules

The modules are in the directory `modules` on the root of a Rave project. You can write a module in two ways:

## With @RaveGen

A module function has the follow structure:

```python
def name_of_module(message):
    ### Do something here with the message

    reply = something ##Build the reply message
    return reply
```
This is the structure for all types of handlers. Now, depending of the handler type, you must write one decorator or another. If you want to see some examples, you must run `ravegen init -m` and the program will generate example modules in the `modules` directory.

### Command Handler

The name of the module function are the command that the function going to response. To tell RaveGen that it is a command, you must write `@Command` decorator:

```python
from ravegen import *

@RaveGen
@Command
def start(message):
	return 'Hello, tell me something'
```

In the previous example that you don't expect arguments. If you do, the  arguments are on the `message` variable:

```python
from ravegen import *

@RaveGen
@Command
def caps(message):
	if message == '':
		return 'The argument is missing'
	return message.upper()
```
On the bot, all text next to the `/caps` command are in `message` variable.

### Message Handler
Depends of the Filter, you must write one decorator or another. For a Message Handler with a text Filter, you must write the `@Text` decorator:

```python
from ravegen import *

@RaveGen
@Text
def echo(message):
	return message
```
This example response to any text message (without a command in the front) with the same text. 

### Error Handler
For a Error Handler, you must write the `@Error` decorator:

```python
from ravegen import *

@RaveGen
@Error
def error(message):
	return 'ERROR: ' + message
```

### Callback Query Handler

RaveGen internally has a Callback Query Handler that handlers the Button queries in [inline menus](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/wiki/RaveGen:-Menus).
If you want to override this Handler, you must write the `@CallBack` decorator:

```python
@RaveGen
@CallBack
def callback(query):
	return "Test"
```
This example override the Callback Query Handler, and now the response for all queries is going to be `Test`

## Without @RaveGen

If you wan't to use the @RaveGen wrapper, you can write the module functions with [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) code and only erase @RaveGen decorator.

```python
from ravegen import *

@Command(passArgs=True)
def caps(bot, update, args):
	text_caps = ' '.join(args).upper()
	update.effective_message.reply_text(text_caps)
```

```python
from ravegen import *

@Text
def echo(bot, update):
	update.effective_message.reply_text(update.effective_message.text)
```

Note that in the caps example, you must write `passArgs=True` in `@Command` decorator to tell [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) that your command receives arguments. With `@RaveGen` you don't need specify this, RaveGen takes care of it. With RaveGen you only cares about the reply message.



