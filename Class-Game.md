### Description
Game manager singleton.


### Member Functions
* void **draw()**

Calls draw function in all gamepieces

* Game* **getGame()**

Returns a pointer to the Game instance. If there is none it creates one.

* Player* **getPlayerObject()**

Return a pointer to the player object.

* void **update(** int delta **)**

Calls update function in all gamepieces. Passes milliseconds elapsed since last call.