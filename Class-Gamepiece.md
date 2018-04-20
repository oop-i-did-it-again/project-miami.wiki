**Inherited by:** Entity

### Description
Base class for all non built-in types.



### Member Functions
* void **draw()** virtual

Called every frame. 


* void **update(** int delta **)** virtual

Called every frame. Number of milliseconds passed since last call is passed in.

### Class Functions
* void **setGM(** Game \*gm **)** static

Sets reference to game manager. Gamepieces are tracked by the Game class. They are added on creation.

### Class Members
* Game \***gm** static

Pointer to game manager object