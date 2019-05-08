# Why use Firebase instead of AppSync?

The decision to use firebase came after we created a test of multiplayer through appsync. 

What we found is that while appsync uses websockets to get the updates from the database what it does not do is use websockets for the updates TO the database.

Appsync uses regular POST requests to modify the database through graphQL. The consequence of this is that the latency of the updates to the database are large enough to be noticeable when using the game. Also the packet order is NOT guaranteed when using regular post requests and you could see that when testing that the player would sometimes return to a position that they were before their current position. 

So we needed a new way to send the movements. Firebase actually has a realtime database that uses websockets for everything. The noticeable difference is extreme and way better than appsync. 

This is why we decided to use firebase over appsync. Although we are using appsync for the leaderboard and profiles. 