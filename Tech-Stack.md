## Techstack
What Technology did we use? We used the cloud application platform **Heroku** to deploy our servers. In the backend we used the **Django** framework with **Python** and in the frontend we used the **NUXTJS** framework with **JavaScript** via **Vue**. For the database, we chose the object-relational database system **PostgreSQL**. This is supported by Django as well as by Heroku.

Heroku
![image](uploads/4c45c60e714d721b10090ce94356a91e/image.png)  
python
![image](uploads/96c3f22a298c383213412fe6b8db9c67/image.png)
Javascript
![image](uploads/96fb1d9c8be51c74cb1cb85be12c6d35/image.png)
Vue
![image](uploads/b09b87e189c66103edc24d2ab57282e0/image.png)
nuxtjs
![image](uploads/1f005ac3da215d907fd751e8dee320e1/image.png)

## Architecture
![image](uploads/e626979c1c89ddd703cb85c11b2330f6/image.png)

In total we have two servers: one in the backend and one in the frontend. The communication is done via websockets using **SocketIO**, which is a JavaScript library for real-time web applications that enables bidirectional real-time communication between web clients and servers. When the clients connect to the frontend they basically create their own client.
Furthermore, we provide access to the game as a **progressive web app**.
