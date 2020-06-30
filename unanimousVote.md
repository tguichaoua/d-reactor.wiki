## Description
Send a message with the caption and display elements in the list. The reactor is fulfilled when all users vote for the same element.

## Resolved value
- `fulfilled`: the selected element.
- `cancelled`: a [`VoteResult`](https://github.com/baanloh/d-reactor/wiki/VoteResult) that represent the current state of vote when it was cancelled.

## Arguments
- `channel` *([TextBasedChannel](https://discord.js.org/#/docs/main/stable/class/TextBasedChannel))*: the channel where the message is posted.
- `caption` *(string)*: the content of the message.
- `users` *([User](https://discord.js.org/#/docs/main/stable/class/User)[])*: a list of user that can vote.
- `list` *(T[])*: the list of element to select.
- `options`: *([ListOptions](https://github.com/baanloh/d-reactor/wiki/ListOptions))*

## Example

```ts
import { Client } from "discord.js";
import { unanimousVote } from "d-reactor";

const client = new Client();

client.on("message", async message => {
   if (message.content.startsWith("!animal") && message.guild) {
      const result = await unanimousVote(
         message.channel,
         "Which is the cutest?",
         message.guild.members.cache.array().map(member => member.user).filter(u => !u.bot), // get every member of the guild
         ["dog", "cat", "mouse", "rabbit", "fox"],
         {
            emojis: ["🐶", "🐱", "🐭", "🐰", "🦊"],
         },
      );

      if (result.status === "fulfilled") {
         await message.channel.send(`Everyone is ok to say that ${result.value} is the cutest.`);
      }
   }
});

client.login(process.env.TOKEN);

```