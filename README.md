![alt text](sokobancapture.png)

## Description
This project creates the game Sokoban, which is a tile-based video game in which the player
controls a worker to push boxes into their designated target locations. The program loads
and displays Sokoban levels, which are created through reading in text levels. The player can
move in the four cardinal directions, but not diagonally. Boxes can be pushed by the player
if there are open spaces or targets, and walls block movement. A victory screen will appear
to congratulate the player upon moving all boxes to their target location, and pressing 'R'
resets the level to the original state. A matrix, stored in row-major order, stores the game
state. SFML has a major presence in this project, as it is utilized for storing sprites and
their textures.


## Usage
Compile the project via `make`, then run the program as follows: 

`./Sokoban <level map>`

Some sample levels are in the project root 



## Acknowledgements
I obtained the victory image from here: https://aimbotjpegforfortnite.blogspot.com/2020/10/fortnite-win-maker.html


