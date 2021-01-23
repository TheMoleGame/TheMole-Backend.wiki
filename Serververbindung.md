*Setup: `pip install python-socketio`*

**SERVER STARTEN**
1. `cd "\path\to\first\mole_backend\folder"`
2. `python manage.py runserver`
3. Öffne http://127.0.0.1:8000/ in deinem Browser

**SERVERVERBINDUNG HERSTELLEN**<br/>
*(ggf. "https://cdn.socket.io/socket.io-1.4.5.js" im Script einbinden)*<br/>
```js
let socket = io.connect('https://ab-backend.herokuapp.com:443')
```

**Subscribing Events**<br/>
```js
/*
 * get player information during lobby. Data is an array of player infos. A player info contains the keys
 * 'player_id' and 'name'.
 * data = [
 *     {'player_id': 0, 'name': 'Lena'},
 *     {'player_id': 1, 'name': 'Johannes'}
 * ]
 */
socket.on('player_infos', data => console.log(data))

/* init data should be something like:
 * {
 *     'player_id': 0,
 *     'is_mole': false,
 *     'map': ...,
 *     'players': [
 *         {'player_id': 0, 'name': 'Shari'}
 *         {'player_id': 1, 'name': 'Kevin'}
 *     ]
 * }
 */
socket.on('init', data => console.log(data))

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

// The following event is not fully implemented:
socket.on('minigame', data => console.log('we now should start a minigame'));

/* data: {'winner': <"Mole"/"Team">, 'reason': <reason>}
   'reason': "moriarty_caught_team", "hindered_team", "destroyed_enough_proofs", "validated_enough_proofs"
*/
socket.on('gameover', data => console.log(data));
```

**Emitting Events**<br/>
```js
// create game. This will also log the game token
socket.emit('create_game', '', data => console.log(data))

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
socket.emit('start_game', {'token': token, 'startposition': Index, 'test_choices': [OCCASIONS]})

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
