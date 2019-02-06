# Introduction

The bots on Telegram are chats that automatically response to certain commands (/start, /caps, /other, etc) or to specific types of messages (text, images, stickers, etc). This responses are separated functions that do something depending of the command or message. In a Rave project, this functions are called modules.

# Handler
On [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot), a [Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.handler.html) is a function that response to commands and messages. At the moment, RaveGen supports the follow Handlers:

- [Command Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.commandhandler.html): With and without arguments. Function that response to commands.
- [Message Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.messagehandler.html): Only with the Text Filter. Function that response to messages.
- Error Handler: Function that response to errors.

# Modules

The modules are in the directory `modules` on the root of the Rave project. Each module contains a [Handler](https://python-telegram-bot.readthedocs.io/en/stable/telegram.ext.handler.html) of [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot).

## Structure

The name of a module file has to been the same name of the function handler inside the file. Depending of the handler type, you must write the module. If you want to see some examples, you must run `ravegen init -m` and the program will generate example modules in the `modules` directory.

### Command Handler
The name of the module file and the function handler are the command that the function going to response. If the handler hasn't arguments, then you only must write the function:

```python
def start(bot,update):
	update.effective_message.reply_text("I'm a bot, please talk to me!")
```

If the handler has arguments, then you must specificate that the function is a Command Handler with `#@Command` tag and that it will receive arguments with `#@Args` tag. This two tags have to be write on the beginning of the file:

```python
#@Command
#@Args
def caps(bot, update, args):
	text_caps = ' '.join(args).upper()
	update.effective_message.reply_text(text_caps)
```

### Message Handler
For a Message Handler with a text Filter, you must write the `#@Text` tag:

```python
#@Text
def echo(bot, update):
	update.effective_message.reply_text(update.effective_message.text)
```

### Error Handler
For a Error Handler, you must write the `#@Error` tag:

```python
#@Error
def error(bot, update, error):
	log = "Update " + str(update) + " caused error " + str(error)
	print(log)
```




