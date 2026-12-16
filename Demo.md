# Tetris
- Setup the game loop
- Creating the grid
- Creating the blocks
- Move the blocks
- Rotate the blocks
- Checking for collisions
- Check for completed rows
- Game over
- Create user interface
- Add score
- Add next block 
- Add sounds


## Game loop
- InitWindow(width , height , title); to initialize the window. If you intialize a window you have to close it as well so CloseWindow(); is called at the end.
- SetTargetFPS(60); to make FPS on every computer the same.
- Game loop is a while loop with condition that checks if windows is open or not with WindowShouldClose() == false.
- BeginDrawing(); to start making stuff and EndDrawing() ; to end everything else goes in between;
- Color in Raylib are stored as struct color = {red, green , alpha}
- Clearbackground(color); is used to change the background of window.


## Creating the grid
- Grid is a 20x10 (20 rows , 10 columns matrix or array) with its top left box being (0,0).
- Make grid class with grid.h header file but the actual implementation of code will be done with grid.cpp.
- #pragma once in grid.h means it will only be included once while compling hence avoiding duplicates.
- Other parts of game do not need to know the attributes such as no of rows and columns hence they are private.
- Grid is nothing but a 2D array with 20 rows and 10 columns.
- Make grid.cpp and start implementing numbers.
- To add new method jump back to grid.h.
- First Intialize the grid to be full of zeros in each cell (We use nested for loop for this).
- Now add a print method to print the state of the grid.
- Then go back to main and make a grid object and test the print function on it.
- Store different colors in a vector By making a function called getCellColors.
- Actually draw the grid now By using this:
    #### How to draw things in rayLib
        - void DrawRectangle(int posX, int posY, int width, int height, Color color)
        - void DrawCircle(int centerX, int centerY, float radius, Color color)
        - void DrawLine(int startPosX, int startPosY, int endPosX, int endPosY, Color color)
        - void DrawPolygon(Vector2 center, int sides, float radius , float rotation, Color color)

- Now write the draw function which takes cellValue as grid[row][col] and uses DrawRectangle function of raylib to draw squares where x = col * cellSize , y = row*cellSize , width = height = cellSize , Color is a color stored in colors vector so we give it as Colors[cellValue] (here cellValue = 0 as the grid only has zeros in it yet).
- Now go back to main file and call the grid.Draw(); function.
- After we run the program we will find that all the cells are of darkGrey color but whole screen turns dark grey since there is no visible space between them.
- To remove that we can provide 1px margin to all the cells so we can do cellSize+1 in x , Cellsize+1 in y,  w-1 and h-1 in DrawRectangle().

## Create the Blocks

There are 7 types of blocks in Tetris, called **Tetrominoes**. Each tetromino consists of 4 occupied cells. Here, `x` represents an empty cell and `Y` represents an occupied cell.

### The 7 Tetrominoes

| Block | Shape |
|:---:|:---:|
| **L Block** | ![L Block](images/L.png) |
| **J Block** | ![J Block](images/J.png) |
| **I Block** | ![I Block](images/I.png) |
| **O Block** | ![O Block](images/O.png) |
| **S Block** | ![S Block](images/S.png) |
| **T Block** | ![T Block](images/T.png) |
| **Z Block** | ![Z Block](images/Z.png) |

### Representing Rotations

- All 7 tetrominoes can rotate through 4 different rotation states.
- To represent the blocks, we imagine a bounding box around each block that is large enough to accommodate all 4 rotations.
- The bounding box is divided into a grid, with the top-left cell labelled `(0,0)`.
- For each of the 4 rotation states, we store only the coordinates of the occupied cells rather than storing every cell in the grid.

### T-Block Rotation States

| Rotation State | Shape | Coordinates (row, col) |
|:--------------:|:-----:|------------------------|
| 0 | ![State 0](images/t_state_0.png) | (0,1), (1,0), (1,1), (1,2) |
| 1 | ![State 1](images/t_state_1.png) | (0,1), (1,1), (1,2), (2,1) |
| 2 | ![State 2](images/t_state_2.png) | (1,0), (1,1), (1,2), (2,1) |
| 3 | ![State 3](images/t_state_3.png) | (0,1), (1,0), (1,1), (2,1) |

All coordinates use `(row, column)` notation with zero-based indexing.

### Writing the block class 
- We will use inheritance for the 7 types of blocks which will inherit from a main block class.
- Make a file called block.h in include folder and write the class code.
- We are giving the block class a cells attribute which is going to be a map of vectors.(A map is basically a dictionary of python which uses key value pairs).
- Here the key is going to be the rotation state of the block and the value is going to be the vector contatining postion of occupied cells.
- To do so create a position class and define its constructor in position.cpp
- Now to actually use the same colours in block and grid we can just copy the code which is not ideal, so what do we do???
- MAKE ANOTHER FILE HEHEH :) (sorry).
- The extern keyword allows us to declare the variable in one file and use it in another file.
- Initialize the Block cellSize , rotationState and colors vector.
- Create all the child classes.
- For L block the cells[key] = {Position(1st cell) , Postion(2nd cell) , Position(3rd cell) , Position(4th cell)} for each key going from 0 to 3 thats is covering up 4 different states.
- Do it for all other blocks.
- Now write a draw function where we actually draw the blocks.
- Store a vector called tiles which store the vector of the occupied cells.
- Apply a for loop on vectors items which are of type Position and hence the x will be item.column * cellSize + 1 (+1 for the margin remember?) and so on for the y.
- Use them in DrawRectangle function as told above(x,y,w,h,color) where w = h = cellSize - 1 and color = colors[id].


## Moving the blocks.
- To move the blocks we can just add row_offset and column_offset to the the origin point of the block grid. which will move the origin and hence the whole blockk.
Refer - ![Origin point of the block](images/block_origin.png)
After adding the offset - ![Offset point added to origin of the block](images/block_offset.png)
- Intialize rowOffset and colOffset in constructor, then make a method Move(int row, int column) which will just update these offsets then make a method called GetCellPostions which will return a vector of occupied cells of the block after the offset is applied and implement this method in Draw() function as tiles = GetCellPostions so that each time the block is drawn it is done so after adding up the offset values called by Move method.
- Currently the blocks generate at top left corner of the grid but in actual game the blocks should generate at middle of grid.
- Just alter the actual positions of block in all child classes of blocks by adding Move(0,3) in their constructors.
- But OBlock is an exception and we have to do Move(0,4) there. Similarly for Iblock Move(-1,3).
- Now before we add inputs actually for better maintainability of code lets add a Game Class, which will serve as the container for all the elements of our game.
- It should contain grid hence define a grid in game.h
- To hold the currentBlock that is visible on the screen, to do this we have to select a random block from all the blocks.
- In game.cpp create a GetRandomBlock method where randomIndex is a random number from 0 to 6 and once we get a block we erase it from the vector so that other blocks get a chance to appear.
- The game class would also have a draw method which will be responsible to draw all the objects on the screen.
- Edit the main file now to use the gameClass.