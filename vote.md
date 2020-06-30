## Description
Send a message with the caption and display elements in the list.

## Resolved value
- `fulfilled`: A [`VoteResult`](https://github.com/baanloh/d-reactor/wiki/VoteResult) that represent the current state of vote when it was fulfilled.
- `cancelled`: A [`VoteResult`](https://github.com/baanloh/d-reactor/wiki/VoteResult) that represent the current state of vote when it was cancelled.

## Arguments
- `channel` *([TextBasedChannel](https://discord.js.org/#/docs/main/stable/class/TextBasedChannel))*: the channel where the message is posted.
- `caption` *(string)*: the content of the message.
- `list` *(T[])*: the list of element to select.
- `duration` *(number)*: the duration of the vote in milliseconds.
- `userFilter` *(([User](https://discord.js.org/#/docs/main/stable/class/User)) => boolean)*: a predicate to determine if a user is allow to react.
- `options`: *([VoteOptions](https://github.com/baanloh/d-reactor/wiki/VoteOptions))*

## Example

```ts
import { Client } from "discord.js";
import { vote } from "d-reactor";

const client = new Client();

client.on("message", async message => {
   if (message.content.startsWith("!animal")) {
      const result = await vote(
         message.channel,
         "What's your favourite ?",
         ["dog", "cat", "mouse", "rabbit", "fox"],
         1000 * 60 * 5, // 5 minutes
         undefined, // anyone can vote
         {
            emojis: ["🐶", "🐱", "🐭", "🐰", "🦊"],
            votePerUser: 1,
         },
      );

      if (result.status === "fulfilled") {
         await message.reply(`The most liked animal(s) is/are ${result.value.top.map(e => e.value).join(", ")}`);
      }
   }
});

client.login(process.env.TOKEN);

```