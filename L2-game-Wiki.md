Welcome to the L2-Game wiki! <br>
**Movement** <br>
movement will be simple left and right with the player at the bottom of the screen using the left and right arrow keys<br>
**Gave overview** <br>
Fruit will fall from the top of the screen for the player to catch, the player can move left and right. The player will try to catch as much fruit as possible to get a higher score. If the player misses too many fruit or catches one of the bombs falling down the game will end and will give the player their score. <br>
**How do you win?** <br>
There is no way to win but get a higher score than you had before. <br>
**How do you lose** <br>
You catch a bomb or miss too many fruit. <br>
**Controls** <br>
Left and right arrow keys will move the player left and right. <br>
**Difficulty** <br>
The game will have 3 difficulties, easy, medium and hard. The harder the difficulty the more bombs will fall and the game will move faster.<br>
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
**Fruit Variables**<br>
`var fPos`
`const FSIZE`
`var fXpos`
`var fYpos`
`var fXspeed`
`var fYspeed` <br>
**Enemy Variables**<br>
`var ePos`
`const ESIZE`            
`var eXpos`
`var eYpos` 
`var eXspeed` 
`var eYspeed` <br>
**Enemy Private Vars**<br>
var enemy = {<br>
    eXpos: eXpos,<br>
    eYpos: eYpos,<br>
    ESIZE: ESIZE,<br>
    eXspeed: eXspeed,<br>
    eYspeed: eYspeed<br>
}//enemy private vars<br>
enemies.push(enemy);<br>
**Fruit Private Vars**<br>
var fruit = {<br>
    fXpos: fXpos,<br>
    fYpos: fYpos,<br>
    FSIZE: FSIZE,<br>
    fXspeed: fXspeed,<br>
    fYspeed: fYspeed<br>
}//fruit private vars<br>
fruits.push(fruit);<br>
**Functions**<br>
**mainloop**<br> Runs 50 times per second, runs other game functions if gameRun = true<br>
**enemyMove**<br>Controls how fast enemies move, when an enemy leaves the bottom of the canvas it resets them to the top and controls collision between the player and the enemies. When an enemy hits a player the health variable decreases by one.<br>
**makeEnemy**<br>Controls the spawning of enemies, where they spawn as well as the speed and private enemy variables.<br>
**drawEnemy**<br>Puts the sprite on the enemies and draws their size.<br>
**fruitMove**<br>Controls the movement of the fruit pickups that the player picks up to increase their score.<br>
**makeFruit**<br>Controls the spawning of fruit, where they spawn as well as the speed and private fruit variables.<br>
**drawFruit**<br>Puts the sprite on the fruit and draws their size.<br>
**keyPressed**<br>Detects when a key is pressed by the player.<br>
**keyReleased**<br>Detects when a key is released by the player.<br>
**PlayerMove**<br>Allows the player to move the player sprite around the canvas.<br>
**colorRect**<br>Fills the canvas the game runs on.<br>
**colorText**<br>Puts text on the canvas the game runs on.<br>

**Describe 2 relevant implications**<br>
Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity. <br>
Aesthetics = ensuring that the program has an attractive art style that is easy on the eyes and will not bore the user. This also allows the enemies and pickups the player is trying to avoid and collect pop out from the background making the game better.  <br>
**Explaining 2 relevant implications**<br>
Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.    <br>
Aesthetics = This is so all users can have a more enjoyable experience when using my game.<br>
**Addressing 2 relevant implications**<br>
Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also tested every stage of the game to ensure all bugs were fixed by the time the game was completed. <br>
Aesthetics = The style of sprites stick out against the background while maintaining the same sort of art style (pixelated). This is to make the objective obvious and help the player to complete their goal.
<br>

**How planning and trialing helped my result** <br>
Without constant planning and work arounds when presented with an error my game would not be where it is now. Several errors changed the way I wrote my code resulting in a more concise and high quality end result. An example of this is removing all the code accepting capitals in my difficulty selection prompt, difficulty = difficulty.toLowerCase(); took the place instead forcing all capital letters to lower case cutting down unnecessary code.

The game had a lot of parts to it that I hadn't originally accounted for and it wasn't until I encountered them in the programming project did I slowly learn how big a problem really was. My first approach to solving some of these problems was having the problems broken down into smaller parts and taking the program on in parts, this helped keep my project process on track and focused. I believed this made me far more productive and solutions focused, without the GitHub platform I would have felt more lost and unsure of what were the next best steps to take in order to keep the project moving. I will use this approach in my projects more often as it does make a difference. Constantly ticking off parts of my project piece by piece helped to keep me focused and made me feel like I was making progress. GitHub kept me on track at all times and it is thanks to this I was able to present a high quality final result.
