**Knobs**
- Used in mainmenu for gamemode selection, left knob used to select one player mode, right knob for two player mode
- Used for snake movement control, depending on which direction you turn the knob the snake turns accordingly

**Display**
- Used to show the game itself, animated snake movement
- The snake is represented using a white moving line, the fruit which the snake picks up is represented by red squares, the background is completely black.
- Also displays the main menu and the speed menu, with custom made text and colored choices below.

**RGB**
- Green color is used when snake eats fruit
- Yellow is used for celebration after a player reaches max score for that game mode (32 for one  player and 16 for two player mode)

- Red for game over

**LED**
- To show score below the display
- In 1 player mode whole LED line is for score, it increases from right to left, with the number of lit up lights representing the score. In 2 player mode it is split in half and each player gets 16 LEDs for their score. It increases from the side the player is on towards the center.
- During celebration, an animation plays in which the the LED lights move to the right in a 100100100.. etc pattern.
- During game over, all LED lights are lit.