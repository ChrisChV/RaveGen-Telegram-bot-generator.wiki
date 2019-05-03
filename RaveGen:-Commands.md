Here we can see the functionality of the commands of RaveGen program. You must run all of the follow commands on root of the Rave project.

### Init
It initialize a new Rave project in the current path. This command create the skeleton for a Rave project: the directories and configurations files. With this command you can chose the hosting platform (Heroku or Google App Engine) and if you want to use a test bot. If you want module examples then you must run `init -m`. This option creates basic modules.

### Create
It creates a Telegram bot from configuration and modules. The bot is in `bot/` directory on root of the Rave project. By default this command creates a bot for deploy locally. If you want to specify the type of bot, you can use:
- `create -d`: It creates a bot for deploy in the Cloud (Heroku or Google App Engine depending of the configuration). It uses the deploy token.
- `create -t`: It creates a bot for deploy locally. It uses the test token if it is configured.


### Deploy
Depends of the bot type and the options, it deploys the bot. By default, the command searches in `bot/` directory an deploy the bot if exists, if not, it creates the test bot. This command has the follow options:
- `deploy -d`: It deploys a bot in the Cloud (Heroku or Google App Engine depending of the configuration). It uses the deploy token.
- `deploy -t`: It deploys a bot locally. It uses the test token if it is configured.

If the bot hasn't created yet, then the deploy command creates the bot.

### Change
**WARNING:** We recommend use a test bot instead this command. This command works with the deploy token.

This command use the Webhook concept. If you don't know what is a Webhook then see this article: [Webhook vs API: What’s the Difference?](https://hackernoon.com/webhook-vs-api-whats-the-difference-8d41e6661652).
When you deploy the bot in the Cloud, the Webhook of the Cloud url is setted, and the bot is running in the Cloud. Now, if you run `deploy -t` command, the program deploys the bot locally, and the webhook is erased (and the bot receives [Updates](https://core.telegram.org/bots/webhooks)). One way to set the Cloud Webhook again is run `deploy -d`, but this command uploads the bot code again and reinitializes the Cloud server. This way takes a while, but you can try. The best way is only change the Webhook url, and this is done by the change command. 

The change command set the Webhook url. By default, deletes the Webhook and deploys the bot locally. This command has the follow options:
- `change -t`: Deletes the Webhook and deploys the bot locally.
- `change -d`: Set the Webhook with the url from the configuration file, without deploy.

### DeleteCloudBot
**WARNING:** This command delete the bot and the application in the Cloud (Heroku or Google App Engine depending of the configuration).