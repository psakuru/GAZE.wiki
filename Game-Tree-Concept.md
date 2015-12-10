Gaze Game Tree Concept
=======================
A game tree maintains the basic information of a game. It is responsible for maintaining the game tree creating new game vertices corresponding to the game states, managing game moves while also maintaining the game history. 

Notation
--------
* `T`  A type that is a model of Game Tree.
* `G` The game element type.
* `gt`  An object of type T.

Associated Types
-----------------

#### 1) vertex_property
```cpp
gaze::game_traits<T>::vertex_property
```
  A vertex_property corresponds to a vertex of game tree. It maintains all the necessary game state information. 

#### 2) vertex_iterator
```c++
gaze::game_traits<T>::vertex_iterator
```
  A vertex_iterator provides access to the vertices of the game tree. Its a refinement of std ForwardIterator.

#### 3) game_state
```c++
gaze::game_traits<T>::game_state
```
  This corresponds to the type of the game element on which the game tree and vertex properties are defined upon.
#### 4) degree_size_type
```c++
gaze::game_traits<T>::degree_size_type
```
   degree_size_type corresponds to the unsigned integral type used for representing the number of child vertices branching off the current vertex.

** `gaze::game_traits<T>::state_value_type`**

## Methods and operators

## Notes