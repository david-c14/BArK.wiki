# Stairway

The stairway tool will create exits either side of a diagonal path, so that the players movements automatically follow a diagonal line. For example, if the play moves left, the avatar moves up as well, and if the player moves up, then the avatar moves left as well.

The one-directional stairway tool will create diagonal path, but the player can only follow that path in one direction. If the path goes up and to the left, then the player cannot come back down and to the right along the same route. This is a much simpler change to your Bitsy game and you should use it if it is sufficient.

The two-directional stairway tool needs to create exits, but also branching dialogs and a variable so that it can tell which way the player wishes to go. If you create a two-directional stairway up and to the left, then the player can also come back down it to the right.

Using the explorer, select the room that you wish to add the stairway to. Then select either a one or a two-directional stairway tool.

The tool shows you the room, and also the path of the stairway. Exits will be added along either side of the path.

You can adjust the start position of the path using the *Up*, *Down*, *Left* and *Right* buttons.  
You can make the path longer or shorter using the *Longer* or *Shorter* buttons.  
And you can change the direction of the diagonal path using the next 4 buttons.  
None of these buttons will work if there is no room for the change to fit within the room.  
When you have selected the path, press the *Make Stairs* button. This will add the exits to the room, and if necessary will also add the variable and branching dialogs.

The room preview also shows you the position of any exits in the room. You will not be allowed to make a stairway if there are already exits in the way.