# Telegram Interface

![Telegram Interface](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/cloud.png)

To send notifications on Telegram, you need to create a Telegram bot and invite him in a group chat where announcements will be made. See [Telegram docs](https://core.telegram.org/bots#creating-a-new-bot) for information on bot setup. The bot is controlled by dedicated commands, meaning it can stay in "privacy mode" and do not have access to other chat messages (this is default in Telegram). You can also register three commands that the bot will support: `/help`, `/ack` and `/status`. This is not strictly required, but Telegram clients make use of this information to facilitate communication.

After creation of bot you will know a "bot token" (some long string). Bot library also needs know the ID of the chat where the bot will speak. The easiest way to find it out is to open a link `https://api.telegram.org/bot<bot-token>/getUpdates`. You will need to insert your bot ID into this link (without angle brackets) before opening. The link will show you what your bot sees. Once opened, type a command like `/help` in the chat, then refresh the API web page. You will see a piece of JSON; find the `"chat"` section and get its ID field. In my case it is some negative integer number.

Apart from group chat, the application also supports communication in private, so you can open chat to the bot and write commands there. This way of communication is convenient when you are testing your bot, to avoid testing traffic in the group chat. If you are using an emulation mode, you can provide ID of your private chat to the application, so that it will respond to you in private. The way of finding out ID of this chat is the same as described above for the group chat.

