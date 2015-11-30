# Gaze Game Tree
A game tree maintains the basic information of a game. It is responsible for maintaining the game tree creating new game vertices corresponding to the game states, managing game moves while also maintaining the game history.

## Notation

* `T`  A type that is a model of Game Tree.
* `gt`  An object of type T.

## Associated Types
1. First ordered list item
2. Another item
⋅⋅* Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
4. And another item.
* gaze::game_traits<T>::vertex_property
..* A vertex_property corresponds to a vertex of game tree. It maintains all the necessary game state information. 
* `gaze::game_traits<T>::vertex_iterator`
* `gaze::game_traits<T>::game_state`
* `gaze::game_traits<T>::state_value_type`
* `gaze::game_traits<T>::degree_size_type`