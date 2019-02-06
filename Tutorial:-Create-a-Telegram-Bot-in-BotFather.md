[@BotFather](https://telegram.me/BotFather) is the chat bot created by Telegram where you can create, configure and edit other bot. In this brief tutorial, I teach you how create and configure a basic Telegram Bot.  

Create
------

- First of all, you need a telegram account. You have to download the mobile app for do this action.

<p align="center">
  <a href="https://telegram.org/"> <img src="https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Tutorial1/wecandoit.png"></a>
</p>


- Now, search [@BotFather](https://telegram.me/BotFather>)  and clic to START

<p align="center">
<a href="https://telegram.me/BotFather"> <img src="https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Tutorial1/botfather.png" width="300" height="300"> </a>
</p>

- BotFather shows you a list of available commands. Run `/newbot` command.

```
  BotFather: Alright, a new bot. How are we going to call it? Please choose a name for your bot.
```

This name appear as chat name. Example:
 
<p align="center">
<img src="https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Tutorial1/example1.png">
</p>

- Write the name of your bot.

```
  BotFather: Good. Now let's choose a username for your bot. It must end in `bot`. Like this, for example: TetrisBot 
  or tetris_bot.
```

The user name is the text that appears next to the `@`. It is unique in Telegram and it serves for search any chat. Because this char is a bot, the username must end in 'bot' Example:

<p align="center">
<img src="https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Tutorial1/example2.png">
</p>

- Write the username for your bot.

```
 BotFather: Done! Congratulations on your new bot. You will find it at...
```

If all is fine, the next message from BotFather gives you the Token of your bot.

<p align="center">
<img src="https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/blob/master/images/wiki/Tutorial1/token.png">
</p>


This token is very important because with it you can communicate with the [Telegram Bot Api](https://core.telegram.org/bots/api) and make your bot start working.

[RaveGen](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator>) only needs this token to generate a basic bot and them deploy it in Heroku for that your people start to use it. And start boasting that you have a bot on telegram.


