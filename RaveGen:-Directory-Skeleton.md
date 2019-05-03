A Rave project has the follow directories:

### Config

This directory stores the configuration file `ravegen.conf`, `requirements` file and `runtime` file. In the configuration is the token of the bot, the type of deploy, the webhook url, and other things that you can change. In the requirements file are the libraries, dependencies and requirements that the Cloud server needs to install to run your bot. In runtime file is the version of python that the Cloud server runs.

### Modules

In this directory are the modules of the bot. If you run `ravegen init -m` the program creates the skeleton and example modules. More information about Modules in [RageGen: Modules](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/wiki/RageGen:-Modules)

### Bot

This directory is created when you run `ravegen create` or `revegen deploy`. It stores the bot file.

### Log

Here is the log file when logs and erros of RaveGen. If the option `log` in the file `config/ravegen.conf` is `no`, then errors and logs won't write on log file.

### Lib (Google App Engine)
When you deploy the bot in Google App Engine, RaveGen creates `lib` directory. Here RaveGen download the libraries specified in `config/requirements`.
