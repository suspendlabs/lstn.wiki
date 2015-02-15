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
4. ```Socket.IO``` checks if there is an existing controller
  * If this ```User``` is the first controller enter the ```Controller Loop```
    1. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
    2. ```Socket.IO``` **sends** _room:controller:playing:request_ to ```Client```
    3. ```Socket.IO``` creates a ```playing_request``` timeout for a short period of time
      * If timeout ends, restart the ```Controller Loop```
    4. ```Client``` checks if it has a song in the it's queue
      * If ```Client``` has a song in the queue
        1. ```Client``` **sends** _room:controller:playing_ to ```Socket.IO```
        2. ```Socket.IO``` deregisters any disconnected controllers
        3. ```Socket.IO **broadcasts** _room:roster:update_ to all ```Clients```
        4. ```Socket.IO``` saves the playing song for the room
        5. ```Socket.IO``` **broadcasts** _room:playing_ to all ```Clients```
        6. ```Socket.IO``` creates a ```playing_duration``` timeout for the duration of the song plus an additional small timeout period
          * If timeout ends, restart the ```Controller Loop```
        7. ```Client``` **sends** _room:controller:playing:position_ to ```Socket.IO``` every **two** seconds
        6. ```Client``` **sends** _room:controller:playing:finished_ to ```Socket.IO``` when the song finishes
        7. ```Socket.IO``` kills all timeouts and restarts the ```Controller Loop```
      * If ```Client``` doesn't have a song in the queue
        1. ```Client``` **sends** _room:controller:empty_ to ```Socket.IO```
        2. ```Socket.IO``` deregisters the ```Client``` as a controller
        3. ```Socket.IO``` restarts the ```Controller Loop```
  * If the ```User``` is not the first controller
    1. ```Socket.IO``` registers ```User``` as a controller

# Becoming a Room Listener
1. ```User``` requests to become a room listener with the Stop Broadcast button
2. ```Client``` **sends** _room:controller:release_ to ```Socket.IO```
3. ```Socket.IO``` deregisters ```User``` as a controller
4. ```Socket.IO``` checks if the ```User``` as the active controller
  * If the ```User``` was the active controller
    1. ```Socket.IO``` restarts the ```Controller Loop```

# Leaving the room
  * Active Controller
    1. ```User``` leaves the room
    2. ```Socket.IO``` detects the disconnected socket
    3. ```Socket.IO``` marks the ```User``` as _disconnected_ in the roster
    5. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
    6. ```Socket.IO``` selects a pickup controller
      * If a pickup controller exists
        1. ```Socket.IO``` **sends** _room:controller:pickup_ to the pickup controller ```Client```
        2. ```Client``` **sends** _room:controller:playing:position_ to ```Socket.IO``` every **two** seconds
        3. ```Client``` **sends** _room:controller:pickup:finished_ to ```Socket.IO``` when the song finishes
        4. ```Socket.IO``` deregisters the ```User``` as the pickup controller
        5. ```Socket.IO``` restarts the ```Controller Loop``` with the same ```User```
      * If a pickup controller does not exist
        1. ```Socket.IO``` removes the ```User``` from the roster
        2. ```Socket.IO``` deregisters the ```User``` as a controller
        3. ```Socket.IO``` **broadcasts** _room:roster:update_ to all ```Clients```
        4. ```Socket.IO``` **broadcasts** _room:playing_ with an empty value to all ```Clients```
        5. ```Socket.IO``` restarts the ```Controller Loop```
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