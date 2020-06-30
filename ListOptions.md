`ListOptions` is a superset of [`ReactorOptions`](https://github.com/baanloh/d-reactor/wiki/ReactorOptions).

## Properties
- `stringify` *((T) => string)*: a function to transform each element of the list into a string. If not set, the default `toString()` of the object.
- `emojis` *([EmojiResolvable](https://discord.js.org/#/docs/main/stable/typedef/EmojiResolvable)[])*: this list of emojis is used to determine the emoji that represent each elements of the list. If the emoji list is shorter than the list of element, default emojis are used.