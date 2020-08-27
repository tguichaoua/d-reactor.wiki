## Description
Send a message to ask for a confirmation with two reactions: ✅ to confirm and ❌ to deny.

## Resolved value
- `fulfilled`: `true` if user click on ✅, `false` if click on ❌
- `cancelled`: `false`

## Arguments
- `message` *([Message](https://discord.js.org/#/docs/main/stable/class/Message) | Promise<[Message](https://discord.js.org/#/docs/main/stable/class/Message)>)*: the message that will receive the reactions.
- `userFilter` *(([User](https://discord.js.org/#/docs/main/stable/class/User)) => boolean)*: a predicate to determine if a user is allow to react.
- `options`: *([ReactorOptions](https://github.com/baanloh/d-reactor/wiki/ReactorOptions))*

## Example

```ts
import { Client, Message } from "discord.js";
import { confirm } from "d-reactor";

const client = new Client();

client.on("message", async message => {
   if (message.content.startsWith("!confirm")) {
      if (await askConfirmation(message)) {
         await message.reply("This is confirmed !");
      } else {
         await message.reply("Action cancelled !");
      }
   }
});

async function askConfirmation(message: Message): Promise<boolean> {
   return await confirm(
      message.channel.send("Are you sure ?"),
      u => u === message.author,
   ).value;
}

client.login(process.env.TOKEN);
```