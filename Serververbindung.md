## Setup
1. `pip install -r requirements.txt`
2. `python3 manage.py runserver`
3. open http://127.0.0.1:8000/ in your Browser

To connect to our heroku server as a client:
```js
let socket = io.connect('https://ab-backend.herokuapp.com:443')
```

## Lobby and Hosting a Game
### Create Game
To create a game, emit the `create_game` event with an empty string message.

**Payload**

The payload has to be an empty string and cannot be omitted.

**Return Value**

Returns the game token of the created game.

### Join Game
When a client wants to join a game in lobby state, he can emit a `join_game` event. This event is also useful to rejoin a game after disconnect. When a player wants to rejoin, he has to use the same name.

**Payload**
```js
{
    'token': <game-token>, // the token of the game to join
    'name': <player-name> // the player name as string 
}
```

### Player Infos
This event is emitted by the server, when a new player connects to a game in lobby state or when a player of this game disconnects.

**Payload**
```js
[
    {
        'name': <player-name> // the name of the player as string
        'player_id': <player-id> // the player id created by the server as integer
    }
]
```

### Start Game
To start a game in lobby state, emit the `start_game` event. 

**Payload**

A single string containing the game token or a dictionary:
```js
<token>
or
{
    'token': <token>, // The token of the game (required)
    'startposition': <index>, // The index of the team start position (default: 4)
    'test_choices': [OCCASIONS], // a list of possible test occasions (default: all)
    'enable_minigames': true/false, // whether to enable minigames or not (default: false)
}
```

### Init Game
Every player receives a `init` event, when the host starts the game. You also receive an `init` event, when rejoining.

**Payload**
```js
{
    'player_id': 0, // The player id of the receiving client
    'is_mole': true / false, // whether you are the mole or not
    'clues': [ // a list of clues, that are initially given for this player
        { /* TODO */ }
    ],
    'rejoin': true / false // whether this init is send, because of a rejoin or normal join
}
```


```js
// data is the new field index
socket.on('move', data => console.log('new field index: ', data))

// data: {'id': <id>}, where <id> is the player id of the player that has to dice, ...
socket.on('players_turn', data => console.log('Its a new players turn. id: ', data['id']))

/*
  data: {
      'player_id': <player_id>,
      'choices': [
          {'type': <occasion_type>},
          {'type': 'move_forwards', 'value': 3}
      ]
  }
  where player id is the player that has to move and 'choices' is a list
  of options the player has to choose from.
*/
socket.on('occasion', data => console.log('player that has to choose occasions:', data['player_id']));

socket.on('follower_move', data => console.log('follower field index:', data));

/* data: {'successful_validation': <Bool>}
   If the validation was successful (is true) all players will get a message.
   If the validation was unsuccessful (is false) the player who wanted to validate his clue will get a message
*/
socket.on('validation_result', data => console.log(data));

/* data: {'from': <Integer>, 'evidence': <evidence>}
   'from' is the player id from which you get the evidence (id=-1 is 'Scotland Yard')
   'evidence' contains the complete object
   TODO: Rename evidence to clue, Accept success value
*/
socket.on('receive_evidence', data => console.log(data));

/* data: {'winner': <"Mole"/"Team">, 'reason': <reason>}
   'reason': "moriarty_caught_team", "hindered_team", "destroyed_enough_proofs", "validated_enough_proofs"
*/
socket.on('gameover', data => console.log(data));
```

## Host -> Backend Events


## Client -> Backend Events
TODO
```js
// join game. Token is logged by the create game call. Multiple clients can connect to the same game
socket.emit('join_game', {'token': '<some token>', 'name': 'bruno'})

/* start game
   'token': <token>
   'startposition': <index of field> - OPTIONAL
   'test_choices': <list of occasions> (max. 2) - OPTIONAL
                   occasion possibilities: 
                       'found_clue', 
                       'move_forwards', 
                       'simplify_dicing', 
                       'skip_player', 
                       'hinder_dicing'
   'all_proofs': true/false (if all players should get all winner clues) - OPTIONAL
*/
socket.emit('start_game', )

// you diced a five. This will trigger a "move" event on every client
socket.emit('player_choice', {'type': 'dice', 'value': '5'})

// This will trigger a "share-evidence" event. TODO: Rename evidence to clue
socket.emit('player_choice', {'type': 'share-evidence', 'with': <player_name>, 'evidence': <evidence_name>})

// This will trigger a "validate-evidence" event. TODO: Rename evidence to clue
socket.emit('player_choice', {'type': 'validate-evidence', 'evidences': <List of evidence objects>})

// This will trigger a "search-evidence" event. TODO: Rename evidence to clue, Accept success value
socket.emit('player_choice', {'type': 'search-evidence', 'success': <Bool>})

// You choosed the move_backwards 5 fields event
socket.emit('player_occasion_choice', {'type': 'move_backwards', 'value': 5});

/* Valid types are:
 * - 'found_evidence'
 * - 'move_forwards'
 * - 'simplify_dicing'
 * - 'skip_player'
 * - 'move_backwards'
 * - 'hinder_dicing'
 * 
 * In case of move_forwards/move_backwards there should also be a "value" field containing the number of fields.
 * "value" should always be positive.
 * In case of skip player there should also be a "name" field, containing the name of the player. TODO: change to id
 * In case of found evidence there should also be a "success" field, containing a Bool. TODO: Rename evidence to clue
 */
```

## Pantomime

### Host Pantomime
The player moving to/over a shortcut field receives a `host_pantomime` event, while all the other players receive a `guess_pantomime` event (with `start == false`). The host also receives a `guess_pantomime` event.

**Payload**
```js
{
    'solution_word': 'small_path', // The word to be pantomimed as string
    'words': ['grotty_canal', 'bright_way', 'cold_street', 'small_path'], // All words from which is guessed (maybe ignored)
    'category': 'escape_route' // The category of the words (maybe ignored)
}
```

### Guess Pantomime
When a player moves over/to a shortcut field, all the other players receive a `guess_pantomime` event (with `start == false`). If the hosting player starts the game, all other clients receive another `guess_pantomime` event (with `start == true`).

**Payload**
```js
{
    'words': ['grotty_canal', 'bright_way', 'cold_street', 'small_path'], // All words from which is guessed
    'category': 'escape_route', // The category of the words (maybe ignored)
    'start': false / true // true, if the game starts, false before the hosting player starts the game
}
```

### Pantomime Start
After some time the hosting player can start the pantomime game by emitting an `pantomime_start` event. This will lead to an `guess_pantomime` with `start == true` event for all other clients.

**Payload**
The payload has to be an empty string and can not be omitted.

### Pantomime Choice
If one player thinks he knows the word he can emit a `pantomime_choice` event.

**Payload**
```js
{
    'guess': 'grotty_canal' // The word the player guessed
}
```

Additional `pantomime_choice` events will overwrite older events. When every player has guessed, the round ends. The round also ends after one minute.

### Pantomime Result
When the round ends every player will receive an `pantomime_result` event.
```js
{
    'success': true/false, // whether all players guessed correctly
    'player_results': [ // a list of results for each player. The hosting player and disconnected players are omitted
        {
            'player_id': <player-id>, // The id of the player
            'success': true / false, // Whether this player guessed correctly
            'guess': 'grotty_canal', // The guess of the player. null if no guess is given.
        }
    ],
    'solution_word': 'small_path', // The solution word
}
```