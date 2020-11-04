``Welcome to the Programming-Project wiki!

**How do you win?** 
There is no winning, I have decided that the game will simply be a endless game where your objective is just to survive for as long as possible in order to obtain a higher score, I guess getting a new high score could be considered winning.
 

**How do you lose?** 
The player loses when their health goes below one. 
 

**How do you play the game/ controls?**
The game is controlled with the four arrow keys for movement and the space bar for a bullet attack.
 

**What sprites are involved?**
I have a ship sprite as the player, a heart as the pickup (+1 health) icon, a fireball with eyes as the enemy and a bullet with eyes for the bullet projectile, all sprites are 2d and in a pixel style.
 

**How does each sprite behave?**
The ship behaves however the player does, the pickups spawn randomly inside the canvas at varying sizes, the enemies spawn at the top of the canvas moving downwards at a random speed and spawn at random sizes in order to shake up the gameplay.
 

**What variables/ constants will you need?**
`var PlayerXpos = 0;`
`var PlayerYpos = 0;`
`const PLAYER_SIZE = 60;`
`var PlayerXspeed = 10;`
`var PlayerYspeed = 10;`
`var ship = new Image();`
`ship.src = 'images/Ship.png'`
These are for the player to function, these variables are used for the enemies and pickups minus the speed ones to ensure I know that they are similar and function in the same way.

`var backgroundheight = 800;`
`var backgroundwidth = 1000;`
`var background = new Image();`
`var Endgame = new Image();`
`background.src = 'images/Background.jpg';`
`Endgame.src = 'images/Endgame.jpg'`
These are for the background to give it a set size and texture.
       
`var leftKeyPressed = false;        `
`var rightKeyPressed = false;        `
`var upKeyPressed = false;       `
`var downKeyPressed = false;`

`const LEFT_KEY = 37;`
`const UP_KEY = 38;`
`const RIGHT_KEY = 39`
`const DOWN_KEY = 40;`
`const SPACE_KEY = 32;`
These are for the player to move no matter where they are on the canvas.
I need Xpos, Ypos, width and height for every sprite in order to have collisions between the different sprites so the game can function as intended. I need constants for my movement keys and space bar so that all my movement and attacks function properly without any bugs and glitches.