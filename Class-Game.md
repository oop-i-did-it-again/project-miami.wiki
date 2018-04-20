### Description
Game manager singleton.


### Member Functions
* void **draw()**

Calls draw function in all gamepieces

* void **addGP(** [Gamepiece](https://github.com/oop-i-did-it-again/project-miami/wiki/Class-Gamepiece) *gp **)**

Returns a pointer to the Game instance. If there is none it creates one.


* Game* **getGame()**

Returns a pointer to the Game instance. If there is none it creates one.

* Player* **getPlayerObject()**

Return a pointer to the player object.

* void **update(** int delta **)**

Calls update function in all gamepieces. Passes milliseconds elapsed since last call.

### Class Members

* vector<[Gamepiece](https://github.com/oop-i-did-it-again/project-miami/wiki/Class-Gamepiece) * > **gp**

Vector of all gamepieces instanciated

* Game ***instance** static

Reference to self