Gaze Game Tree Concept
=======================
A game tree maintains the basic information of a game. It is responsible for maintaining the game tree creating new game vertices corresponding to the game states, managing game moves while also maintaining the game history. 

Notation
--------
* `T` A type that is a model of Game Tree.
* `G` The game state type.
* `V` The game vertex type
* `gt`  An object of type T.

Associated Types
-----------------
| Name          | Type          | Syntax| notes |
| ------------- |:--------:|:-----:|:------------------------------:|
| vertex_property      | `V` | `gaze::game_traits<T>::vertex_property` |A vertex_property corresponds to a vertex of game tree. It maintains all the necessary game state information. |
| vertex_iterator      | iterator pointing to `V` | `gaze::game_traits<T>::vertex_iterator` |A vertex_iterator provides access to the vertices of the game tree. It's a refinement of std ForwardIterator. |
| game_state      | `G` | `gaze::game_traits<T>::game_state` |This corresponds to the type of the game element on which the game tree and vertex properties are defined upon. |
| degree_size_type      | unsigned integer | `gaze::game_traits<T>::degree_size_type` | It corresponds to the unsigned integral type used for representing the number of child vertices branching off the current vertex. |
| state_value_type      | Comparable type | `gaze::game_traits<T>::state_value_type` | A comparable type used to represent the state value of a Game state |

## Methods and operators

## Notes