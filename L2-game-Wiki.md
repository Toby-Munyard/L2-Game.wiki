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
`var basket = new Image();`
`basket.src = 'images/basket.png'`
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
<br>
**Key Parts of Code Broken Down**<br>
function enemyMove(){} and function fruitMove(){}<br>
enemyMove and fruitMove are the functions used for collision between the player and other objects, enemies and fruit. When the player and an enemy overlap the player's health decreases by one, without this the game would not be able to end and function as it does now. When the player and a piece of fruit overlap the player's score increase by one, without this scoring would not be possible, an essential part of the game. <br>
**Describe 2 relevant implications**<br>
Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity. <br>
Aesthetics = ensuring that the program has an attractive art style that is easy on the eyes and will not bore the user.  <br>
**Explaining 2 relevant implications**<br>
Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.    <br>
Aesthetics = This is so all users can have a more enjoyable experience when using my game.<br>
**Addressing 2 relevant implications**<br>
Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also tested every stage of the game to ensure all bugs were fixed by the time the game was completed. <br>
Aesthetics = The style of sprites stick out against the background while maintaining the same sort of art style (pixelated). This is to make the objective obvious and help the player to complete their goal.
<br>
**How planning and trialing helped my result** <br>
Without constant planning and work arounds when presented with an error my game would not be where it is now. Several errors changed the way I wrote my code resulting in a more concise and high quality end result. An example of this is removing all the code accepting capitals in my difficulty selection prompt, difficulty = difficulty.toLowerCase(); took the place instead forcing all capital letters to lower case cutting down unnecessary code.