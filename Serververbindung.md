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
socket.on('move', data => console.log('got move event: ', data))

socket.on('your_turn', data => console.log('now its my turn'))
```

**Emitting Events**<br/>
```js
# create game. This will also log the game token
socket.emit('create_game', '', data => console.log(data))

# join game. Token is logged by the create game call. Multiple clients can connect to the same game
socket.emit('join_game', {'token': '<some token>', 'name': 'bruno'})

# you diced a five. This will trigger a "move" event on every client
socket.emit('player_choice', {'type': 'dice', 'value': '5'})
```
