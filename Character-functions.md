There are two types of character functions.

1. functions on specific characters
2. global functions

### Character specific functions

There is a hole article on those functions [here](https://github.com/torch-ly/torch-ly-js-api/wiki/The-Character-class).

### Global functions

Those functions are located in `torchly.characters`.

Function name | return value | parameters | description
--- | --- | --- | ---
`add` | void | `character: Character` | add a new Character
`removeByID` | void | `id: string`| find character and removes it
`getByID` | `Character OR undefind`| `id: string`| returns the character with the the provided id or undefined if the is none
`forceUpdateCharacters` | void | - | query characters from backend, even if there is no subscription trigger
`moveRelative` | void | `id: string, point: {x: number, y: number}` | moves character by specified fields
`subscribeChanges` | void | `id: string, callback: Function` | works same as a normal subscription to a character (*)
`unsubscribeChanges` | void | `id: string, callback: Function` | works same as a normal unsubscription to a character (*)

\* [Here](https://github.com/torch-ly/torch-ly-js-api/wiki/Subscribables) is shown how subscriptions work.