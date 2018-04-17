<a href="https://speckledhunger.github.io/chess">Chess Game</a>

This Wiki page contains information about the Chess game and Instructions for the advanced options, available for users wanting to add more customisation to their experience. All code is my own.

**Coordinate System:**

There is an inbuilt positional system within the Chess board. It is important to remember the layout of this when delving into the **Advanced Options**. The numbers go from left to right on each row (Row 1 = [1,2,3,4,5,6,7,8], Row 2=[9,10,11,12,13,14,15,16]). The ID of each element is written in the format **\_x\_** with **x** performing the role of grid position using the previously stated rules.

**Activating Castling and Promotion (Pawn to Queen):**

The boxes are already ticked upon initialisation and can be found in the **Advanced Options** menu.
Tick the box to enable the feature. Once a feature has been enabled, the said feature occurs when certain criteria are met.

**Advanced Saving:**

The file is saved whenever it is loaded. Any file not accessed for a year will be deleted. These options enable for multiple save files, extra pieces to save and altering the default layout. To add another piece to the board that is unable to be produced during regular gameplay (e.g. A ninth pawn on your side) then '**Save**' and click '**Advanced Options**'. Then select the colour and piece type using the drop-down menus, select the number of the piece (9 in our example due to the ninth pawn being added) and then type in the coordinate of the desired piece using the format **\_x\_** where **x** is an integer from 1 to 64 inclusive and corresponds to a square on the grid. To view any additional pieces click **Load**. **Note:** this piece will not be deleted upon deletion of the save file and so will have to be manually deleted. Adding **multiple save files** is simple. Type in the save file you want to edit or view (0 to 999 inclusive) then click the option. If you want to be able to edit the file using the regular save buttons click '**Select File**' and close the options. Finally, to alter the **default layout** simply save using file '0'.

**Gameplay:**

To play the game simply click on the piece you want to move and some squares may turn yellow (if they don't you cannot move that piece). Click on a yellow square to move your piece. Red squares mean a piece can be taken. If there are yellow squares but you wish to move another piece click the piece. If you don't want to move another piece but don't want to move the current piece click '**Reset Turn**'. The game will cease to function upon checkmate.