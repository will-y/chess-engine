# Chess Engine Design Plan
## Crate / module layout:
### Chess Engine (bin)
The main crate that will handle simulating games and creating different chess bots.
Will include a simple command line interface to play games / view results.

#### Modules + API
- main
  - contains some common structs?
  - will probably just be reexporting a lot of things
  - main method with command line processing
- board
  - new_board
  - board related structs
  - get valid moves
  - play move
  - is_checkmate
  - is_move_valid?
- engines
  - trait for engine
    - play_move(board: &Board, validMoves: Vec<Move>)
  - engine definitions
- simulation
  - sim_game(engine1: &Engine, engine1: &Engine) -> GameResult
- tournament
  - run_tournament(engines: Vec<&Engine>)

### Game Viewer
Vulkan interface to view and play games with graphics
Will pull in the Chess Engine and call the same methods that the command line interface does

### NN stuff
NN or other advanced stuff should go into its own crate
