# Gaze Game Tree
A game tree maintains the basic information of a game. It is responsible for maintaining the game tree creating new game vertices corresponding to the game states, managing game moves while also maintaining the game history. 

## Notation

* `T`  A type that is a model of Game Tree.
* `G` The game element type.
* `gt`  An object of type T.

## Associated Types

### vertex_property
``` cpp
gaze::game_traits<T>::vertex_property
```
 A vertex_property corresponds to a vertex of game tree. It maintains all the necessary game state information. 

### vertex_iterator
``` cpp
gaze::game_traits<T>::vertex_iterator
```
 A vertex_iterator provides access to the vertices of the game tree. Its a refinement of std ForwardIterator.

### game_state
``` cpp
`gaze::game_traits<T>::game_state`
```
  This corresponds to the type of the game element on which the game tree and vertex properties are defined upon.
* `gaze::game_traits<T>::state_value_type`
* `gaze::game_traits<T>::degree_size_type`