## Description
Add reactions to the message and execute the action when a user click on the reaction.

## Resolved value
- `fulfilled`: *this reactor is never fulfilled*.
- `cancelled`: `void`

## Arguments
- `message` *([Message](https://discord.js.org/#/docs/main/stable/class/Message) | Promise<[Message](https://discord.js.org/#/docs/main/stable/class/Message)>)*: the message that will receive the reactions.
- `...buttons`: a list of buttons with the following properties:
  - `emoji` *([EmojiResolvable](https://discord.js.org/#/docs/main/stable/typedef/EmojiResolvable))*: the emoji used for the reaction.
  - `clicked` *( ([User](https://discord.js.org/#/docs/main/stable/class/User), [Reactor](https://github.com/baanloh/d-reactor/wiki/Reactor)<never, void>) => void | Promise\<void\> )*: the callback executed when a user click on the reaction. 

## Example

```ts
import { Client } from "discord.js";
import { buttons } from "d-reactor";

const client = new Client();

client.on("message", async message => {
   if (message.content.startsWith("!buttons")) {
      let value = 0;
      const m = await message.channel.send(`The value is ${value}`);
      buttons(
         m,
         {
            emoji: "➕",
            async clicked() {
               await m.edit(`The value is ${++value}`);
            }
         },
         {
            emoji: "➖",
            async clicked() {
               await m.edit(`The value is ${--value}`);
            }
         },
         {
            emoji: "❌",
            async clicked(u, r) {
               await m.delete();
               await m.channel.send(`Stopped by ${u}, the final value is ${value} !`);
               r.cancel();
            }
         },
      );

   }
});

client.login(process.env.TOKEN);

```