There are two types of player functions.

1. functions on specific players
2. global functions

### Character specific functions

There is a hole article on those functions [here](https://github.com/torch-ly/torch-ly-js-api/wiki/The-Player-class).

### Global functions

Those functions are located in torchly.players.

Function name | return value | parameters | description
--- | --- | --- | ---
add | void | `Player` | add a new Player
getCharactersByPlayerID | `Character[]` | `id: string` | returns all characters controlled by the player with the provided id
forceUpdatePlayers | void | - | query players from backend, even if there is no subscription trigger
getByID | `Player OR undefind` | `id: string` | eturns the player with the the provided id or undefined if the is none
`subscribeChanges` | void | `id: string, callback: Function` | works same as a normal subscription to a player (*)
`unsubscribeChanges` | void | `id: string, callback: Function` | works same as a normal unsubscription to a player (*)

\* [Here](https://github.com/torch-ly/torch-ly-js-api/wiki/Subscribables) is shown how subscriptions work.