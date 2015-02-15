# Room Registration
1. ```User``` joins room
2. ```Client``` queries the ```API``` for the room metadata including the ```User``` queue
3. ```API``` pulls the ```User``` queue from ```Rdio``` and returns it to the ```Client```
4. ```Client``` **sends** _room:connect_ to ```Socket.IO``` with the ```User``` metadata
5. ```Socket.IO``` saves the socket connection information and updates the room's roster with the ```User``` metadata.
6. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```.
7. ```Client``` receives roster and updates it's scope variables

# Becoming a Room Controller
1. ```User``` requests to become a room controller with the Broadcast button
2. ```Client``` **sends** _room:controller:request_ to ```Socket.IO```
3. ```Socket.IO``` registers the ```User``` as a controller
4. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
5. ```Socket.IO``` checks if there is an existing controller
  * If this ```User``` is the first controller
    1. ```Socket.IO``` sets next controller as current controller
    2. ```Socket.IO``` starts the "Select Controller" routine

# Becoming a Room Listener
1. ```User``` requests to become a room listener with the Stop Broadcast button
2. ```Client``` **sends** _room:controller:release_ to ```Socket.IO```
3. ```Socket.IO``` deregisters ```User``` as a controller
4. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```

# Select Controller
1. ```Socket.IO``` **sends** _room:controller:playing:request_ to next controller ```Client```
2. ```Socket.IO``` creates a ```playing_request``` timeout for a short period of time
  * If timeout ends
    1. ```Socket.IO``` determines the next controller
    2. ```Socket.IO``` starts the ```Select Controller``` routine again
3. ```Client``` checks if it has a song in the it's queue
  * If ```Client``` has a song in the queue
    1. ```Client``` **sends** _room:controller:playing_ to ```Socket.IO```
    2. ```Socket.IO``` starts the ```Playing Music``` routine
  * If ```Client``` doesn't have a song in the queue
    1. ```Client``` **sends** _room:controller:empty_ to ```Socket.IO```
    2. ```Socket.IO``` determines the next controller
    3. ```Socket.IO``` deregisters the ```Client``` as a controller
    4. ```Socket.IO **broadcasts** _room:roster:update_ to all ```Clients```
    5. ```Socket.IO``` starts the ```Select Controller``` routine again

# Playing Music
1. ```Socket.IO``` saves the playing song for the room
2. ```Socket.IO``` **broadcasts** _room:playing_ to all ```Clients```
3. ```Socket.IO``` creates a ```playing``` timeout for the duration of the song
4. ```Socket.IO``` finds the next controller in the controller queue
5. The ```playing``` timeout ends and ```Socket.IO``` starts the ```Select Controller``` routine

# Leaving the room
  * Active Controller
    1. ```User``` leaves the room
    2. ```Socket.IO``` detects the disconnected socket
    3. ```Socket.IO``` removes the ```User``` from the roster
    4. ```Socket.IO``` deregisters the ```User``` as a controller
    5. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
  * Controller
    1. ```User``` leaves the room
    2. ```Socket.IO``` detects the disconnected socket
    3. ```Socket.IO``` removes the ```User``` from the roster
    4. ```Socket.IO``` deregisters the ```User``` as a controller
    5. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
  * Listener
    1. ```User``` leaves the room
    2. ```Socket.IO``` detects the disconnected socket
    3. ```Socket.IO``` removes the ```User``` from the roster
    4. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```

# Empty Controller Queue
When ```Socket.IO``` encounters an empty controller queue, it stops the ```Controller Loop```