Welcome to the L2-Game wiki! <br>
**Movement** <br>
movement will be simple left and right with the player at the bottom of the screen using the left and right arrow keys<br>
**Gave overview** <br>
Fruit will fall from the top of the screen for the player to catch, the player can move left and right. The player will try to catch as much fruit as possible to get a higher score. If the player misses too many fruit or catches one of the bombs falling down the game will end and will give the player their score. <br>
**How do you win?** <br>
There is no way to win other than getting a higher score than you had before. <br>
**How do you lose** <br>
You catch a bomb or miss too many fruit. <br>
**Controls** <br>
Left and right arrow keys will move the player left and right. <br>
**Difficulty** <br>
The game will have 3 difficulties, easy, medium and hard. The harder the difficulty the more bombs will fall and the game will move faster.
**Variables** <br>
**Player Variables** <br>
`var pXpos`
`var pYpos`
`const PSIZE`
`var pXspeed`
`var pYspeed`
`var sans = new Image();`
`sans.src = 'images/sans.png'`
<br>
**Background Variables** <br>
`var backgroundheight`
`var backgroundwidth`
`var background = new Image();`
`var gameEnd = new Image();`
`background.src = 'images/Background.jpg';`
`gameEnd.src = 'images/gameEnd.jpg';`
<br>
**Movement Variables** <br>
`var leftKeyPressed = false;`
`var rightKeyPressed = false;`
<br>
**Movement Constants** <br>
`const LEFT_KEY = 37;`
`const RIGHT_KEY = 39;`
