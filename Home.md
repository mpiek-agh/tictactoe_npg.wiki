# Introduction

The basic version of the tic-tac-toe game is a simple game in which two players (one using the symbol "X" and the other "O") take turns placing their symbols on a grid, usually with dimensions of 3x3. The goal of the game is to arrange three of your symbols in a row (horizontally, vertically, or diagonally) before your opponent does. The player who achieves this goal wins the round.

In our project, this basic version has been modified with additional options such as a time-based game mode, the ability to undo moves, and different board dimensions. These modifications were introduced to make the gameplay more diverse and challenging.

The game requires strategic thinking to block the opponent while simultaneously aiming for your own victory. It is a simple yet demanding logic game that can provide a lot of entertainment and competition.

# Instruction

The goal of the game:
The objective of the game of Tic-Tac-Toe is to place three or more of your symbols in a row - horizontally, vertically, or diagonally - on the grid board. The player who achieves this wins the round.

Rules:

1. Board: The game is played on a square board with a specified size. The standard board is 3x3, but you can also play on larger boards like 4x4, 5x5 or 6x6 depending on your choice.

![image](https://github.com/mpiek-agh/tictactoe_npg/assets/81173303/f9e6c88f-5aa1-4fa5-9d14-389105042b21)


2. Players: The game is played by two players or one player against the computer. One player choose name and a symbol from X, O, #, $, %, &, M, W, and the color from Cyan, Magenta, Blue, Green, Red, Yellow the other player chooses a symbol and a color different from the first one. 

![image](https://github.com/mpiek-agh/tictactoe_npg/assets/81173303/5620d373-64c6-44c1-b3fb-3600dc42b3fb)


3. Moves: Players take turns making moves by placing their symbols on the board. Choose a place of your symbol by arrows or letters (w,s,a,d,k,l,i,j) and enter.

![image](https://github.com/mpiek-agh/tictactoe_npg/assets/81173303/1d86d197-7bd2-42f3-a494-068f6c202440)


4. Victory: The game ends when one of the players forms three or more of their symbols in a row - horizontally, vertically, or diagonally. That player wins the round.

5. Draw: If the board is filled, and no player achieves victory, the game ends in a draw.

6. Undo Move: you may have the option to undo your last move. Depends of confirmation.

![image](https://github.com/mpiek-agh/tictactoe_npg/assets/81173303/94387cb4-2d62-44a1-ae72-4a281a5191d5)


7. Statistics: Keep track of win statistics for different players. You can check your achievements in the game.

8. Time Mode: There is a time mode where each player has limited time to make a move. You can choose a time of 15, 30, 60, 75, 90, 105 or 120 seconds.

![image](https://github.com/mpiek-agh/tictactoe_npg/assets/81173303/64493fc5-237e-43a9-a4bb-964485cc2222)



Strategy:

-- Try to block your opponent, preventing them from forming three symbols in a row.

-- Simultaneously, aim to create your own line of symbols to achieve victory.

# Game with computer

"Gra z komputerem" feature is based on minimax algorythm. To find a perfect way to win computer simulates possible further moves of it's opponent for current state of game board. First turn is being randomly chosen between player or computer move. Goal is to beat computer's algorythm and beacome a winner.

# Features

1. Playable on boards of 3x3, 4x4, and 5x5.
2. Playing against the computer.
3. Records and stores win statistics even after exiting the program.
4. Ability to undo a move.
5. Time-based gameplay mode.
6. Player profiles and personalization.

# Instalation

1. Download the archive from the repository. --> https://github.com/mpiek-agh/tictactoe_npg.git
2. Extract the archive to the main game folder.
3. Launch the game using Visual Studio Code or using the terminal.

# Stack

1. Python > 3.8

2. Curses:

--> https://docs.python.org/3/howto/curses.html 

--> https://www.youtube.com/watch?v=Db4oc8qc9RU 


# Standards

1. Code in English.
2. Comments in Polish.
3. File names - snake_case.
4. Variable and function names - snake_case.
5. Class names - CamelCase.

# Authors

1. Kamil Drożdż
2. Kacper Nowakowski
3. Adam Palka
4. -
