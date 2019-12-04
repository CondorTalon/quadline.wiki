
***
# **Documentation**
***
## Navigation
<a name="top"></a>
1. [Directory Structure](#dirst)
2. [Major Classes and Methods](#major)
3. [Extending the game](#extend)

***


## Directory Structure
<a name="dirst"></a> 
* `.idea` contains XML files.
* `GameController.py` contains Python source code
* `Licence.md` Text file containing license information.
* `MANUAL FOR QUADLINE.pdf` PDF file for manual
* `Player.py` contains Python source code
* `Quadline.py` contains Python source code
* `QuadlineGUI.py` contains Python source code
* `Quadline.py` contains Python source code

***
## Major Classes and Methods
<a name="major"></a> 
* The `Quadline` class contains the logic behind the whole game
  * `make_move`: makes a move for the current player at the specified column.
  * `is_game_over`: returns whether the game is over or not.
  * `get_winner`: returns the string color of the player who won.
  * `get_last_move`: Returns the column number where the last move was made.
  * `get_current_player`: Returns the player with the current move.
  * `get_other_player`: Returns the player that doesn't have a turn. 
  * `__init__`: Instantiates a new game.
* `QuadlineGUI` provides the user interface for the game
  * `__init__`: instantiates and creates the GUI for the whole game.
* `QuadlineGrid` represents the grid on which the game is played
  * `__init__`: instantiates a new grid
  * `grid_string`: prints the Quadline grid
  * `check_bounds`: checks if the specified row and column are in the grid location.
  * `valid_column`: checks if there is space in the column specified that new tokens can occupy.
  * `depth`: returns the lowest unspecified place in the column
  * `drop_token`: adds the player token in the grid at the specified column and returns the result of the move
  * `get_token`: check a specified row and column to return the token at the specified place.
  * `check_quadline`: given the location and the direction, checks to see if that specified direction results in a quadline.
  * `is_quadline`: checks if a quadline has been formed on the grid.
  * `available_moves`: checks if the grid still has available moves.

***
## Extending the Game
<a name="extend"></a>
**Option 1: Add Animations**
* You can add animations and effects for actions such as when a player drops a token or when a player wins.
* Use the pyGame module to add animations to the game.

**Option 2: Make the GUI more appealing**
* You are free to change the color of the board, the token, and the background, or the button font, the size of the board compared to the game window, etc., in the `QuadlineGUI` class. You can read helpful comments in the `__init__` method to understand how existing code works and modify as you please.

**Option 3: Implement Different Game Strategies**
* You can create computer players with different strategies to play against you, or even have them play against each other.
* An example strategy can be implementing a computer player that makes the best possible move, i.e. A player that always
make the move that results in it having the longest line of tokens. 

**Option 4: Bend the Rules**
* You can change the rules of the game as you please. Try changing the board dimensions, the sequence that players play, or even disable the gravity so that you play by pushing the tokens instead! The code of Quadline can be easily adjusted to fit your needs and wants.
  


 
