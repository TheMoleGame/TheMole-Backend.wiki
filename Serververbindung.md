*Setup: `pip install python-socketio`*
<br/>
**SERVER STARTEN**
1. `cd "\path\to\first\mole_backend\folder"`
2. `python manage.py runserver`
3. Öffne http://127.0.0.1:8000/ in deinem Browser
<br/>
**SERVERVERBINDUNG HERSTELLEN**<br/>
*(ggf. "https://cdn.socket.io/socket.io-1.4.5.js" im Script einbinden)*<br/>
`var socket = io.connect('http://127.0.0.1:8000');`
<br/>
**LISTENER**<br/>
Mit `socket.on('listener', function)` kann ein Event vom Server ausgelöst werden. Die Variable z.B. `listener` ist vom Server vorgegeben.<br/>
Beispiel: `socket.on('mole_init_response', data => console.log('init response: ', data));`
<br/>
**SERVERAUFRUF**<br/>
Mit `socket.emit('function', message);` kann ein Serveraufruf ausgeführt werden.<br/>
Beispiel: `socket.emit('mole_init', JSON.stringify("heyhey"));`
