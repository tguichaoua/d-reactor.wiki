These options are shared by all functions.

## Properties

- `duration` *(number)*: If set, the reactor is cancelled with the status `timeout` after this amount of time (in milliseconds) after all reactions being set.
- `deleteMessage` *(boolean)*: If set to true, the message is deleted just before the reactor value is resolved. (default is false)