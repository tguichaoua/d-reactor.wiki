# VoteResult
## Properties

- `ordered` *(VoteElement[])*: An array that contains all element ordered by vote count (most voted first).
- `top` *(VoteElement[])*: an array of elements that received the most votes but are ex aequo. 
- `bottom` *(VoteElement[])*: an array of elements that received the less votes but are ex aequo. 

# VoteElement
## Properties
- `value` *(T)*: an element of the list.
- `users` *([User](https://discord.js.org/#/docs/main/stable/class/User)[])*: users that vote for this element.