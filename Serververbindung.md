**SERVER STARTEN**
1. `cd "\path\to\first\mole_backend\folder"`
2. `python manage.py runserver`
3. Öffne http://127.0.0.1:8000/ in deinem Browser

**SERVERVERBINDUNG HERSTELLEN** \n
*(ggf. "https://cdn.socket.io/socket.io-1.4.5.js" einbinden)*
`var socket = io.connect('http://127.0.0.1:8000');`

**LISTENER** \n
Mit `socket.on('listener', function)` kann ein Event vom Server ausgelöst werden. Die Variable z.B. `listener` ist vom Server vorgegeben.
Beispiel: `socket.on('mole_init_response', data => console.log('init response: ', data));`

**SERVERAUFRUF** \n
Mit `socket.emit('function', message);` kann ein Serveraufruf ausgeführt werden.
Beispiel: `socket.emit('mole_init', JSON.stringify("heyhey"));`
