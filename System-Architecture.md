## System structure

* core: orchestrates communication between modules
* camera interface: captures images from the webcam
* image processor: takes as input a webcam image and turns it into a `BlindBoard` object
* chess module: contains all chess-related concepts and logic (based on the `python-chess` module); can derive a move from two consecutive `BlindBoard`s, and tell whether a move is valid within a game
* chess engine interface: in the case of player-vs-computer games, handles communication with a chess engine like GNU-chess to recieve the move of the computer


## Core orchestration
Interaction with the system will be done through a shell, with commands like `new game`, `next move`, etc. The logic is something like:

* if `new game`, request calibration images and instantiate `ImageProcessor`;
* While the game is on:
  * If new move, get webcam image, compute `BlindBoard` and compare to previous `BlindBoard` to deduce move.
  * If move is invalid, complain and wait for valid move.
  * If move is valid (player-vs-player): continue.


## TODO

* use `python-chess` classes to replace the contents of the `chess` submodule (board, moves) and re-write the tests accordingly
* write tests for the image processor (integrated with existing test framework)
* build the camera interface
* write the core logic



## `python-chess`

* BaseBoard, Piece, Move
* value of python-chess is to check that a move is valid.
* How to plug this into current logic?
* Board class has methods `is_game_over()` and `is_valid(Move)` that will be used inside the core logic.
* We need to compute a Board object from two BlindBoards. so essentially we need to re-write the `diffreader` using the Move class from python-chess.
* Castling encodings:
   * kingside =  `e1g1`  or `e8g8`  
   * queenside = `e1c1` or  `e8c8`

![Chessboard](https://upload.wikimedia.org/wikipedia/commons/a/a7/Chess_board_blank.svg)