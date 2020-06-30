## Description
Send a message with the caption and display the list. Ask for a user to select item into the list. The reactor is fulfilled as soon as the user select the correct number of element.

## Resolved value
- `fulfilled`: An array with the selected elements.
- `cancelled`: An array with the selected elements when the reactor was cancelled.

## Arguments
- `channel` *([TextBasedChannel](https://discord.js.org/#/docs/main/stable/class/TextBasedChannel))*: the channel where the message is posted.
- `caption` *(string)*: the content of the message.
- `user` *([User](https://discord.js.org/#/docs/main/stable/class/User))*: the user who can select.
- `list` *(T[])*: the list of element to select.
- `count` *(number)*: the number of element that the user must select.
- `options`:
  - see [ReactorOptions](https://github.com/baanloh/d-reactor/wiki/ReactorOptions) 
  - see [ListOptions](https://github.com/baanloh/d-reactor/wiki/ReactorOptions)
  - `minimum` *(number)*: define the minimum number of element that can be selected. Must be lower that `count`. If definied, add a ✅ button to submit the selection if the minimum quota is respected.

## Example

```ts
import { Client } from "discord.js";
import { select } from "d-reactor";

const client = new Client();

client.on("message", async message => {
   if (message.content.startsWith("!animal")) {
      const result = await select(
         message.channel,
         "Select your 2 favorite animals!",
         message.author,
         [ "dog", "cat", "mouse", "rabbit", "fox" ],
         2,
         {
            emojis: [ "🐶", "🐱", "🐭", "🐰", "🦊" ],
         },
      );

      if (result.status === "fulfilled") {
         await message.reply(`${result.value[0]} and ${result.value[1]} are also my favourites ! ^^`);
      }
   }
});

client.login(process.env.TOKEN);

```