**Objective**

Collide the main character with balls whose color is not same as main character. The color of the main character will change each time it collides. The balls are moving from top to bottom at certain speed. Colliding with wrong balls will reduce life and colliding with right balls will add points.

**Gameplay Mechanics**

The world contains the main character and different colored balls. The main character can move sideways only. The balls will be moving from top to bottom of screen. The player has to move the main character such that it avoids the balls of color same as the color of main character and collide with balls of different color. The color of the main character will change to the ball color with which it collides.

**Level Design**

Initial levels will have the balls moving slowly and there will be fewer balls coming. As the levels progress the reaction time for player will reduce. Additionally there will be some special balls in higher levels. These special balls will either blow up all wrong balls in one go or change the color of few balls. These special balls will again be of two types - good and bad. And hence it will either help player or make it more difficult.

**Technical**

Scenes

* Main Menu
* Gameplay
* Level Select (levels will be unlocked only if the user clears previous)

Controls/Input

* Touch based controls
* Slide left/right to move left/right the main character

Classes/CCBs

* Scenes
* Main Menu
* Level Select
* Gameplay
* Nodes/Sprites
* Entity (abstract superclass)
* MainCharacter
* WorldObject (abstract superclass)
* Ball

**MVP Milestones**

Prototype weeks

Week 0

* Design the board
* Implement Moving Balls
* Design Main Character
* Main Character movement


Week 1 
* Points and Life Part
* Implement Collision

Actual Game development

Week 1
------
* Design and Implement Special Balls
 * 2x - points start increasing by 2 (doubles last point scale) - it should also double the rate at which     special balls appear (this should appear only after 60 points)
 * After 100 points and after 200 and 500 increase the speed of balls moving down
 * Ligthning: to remove all the balls from screen
 * Blast: colorful to remove all the balls of same color as character
 * 1 up - get extra life
 * Add Lottery type ball - once in 100 points - which adds 100 points 

Complete:
* Design and Implement Special Balls
 * 2x - points start increasing by 2 (doubles last point scale) - it should also double the rate at which     special balls appear (this should appear only after 60 points)
 * After 100 points and after 200 and 500 increase the speed of balls moving down
 * Ligthning: to remove all the balls from screen
 * Blast: colorful to remove all the balls of same color as character
 * 1 up - get extra life

Incomplete:
 * Add Lottery type ball - once in 100 points - which adds 100 points 

Week 2
------
* On boarding experience
  * Display messages the first time the user is playing
* Pause, Restart buttons
* About us - Copyright page

Complete
* Pause, Restart buttons

In Progress
* On boarding experience
  * Display messages the first time the user is playing

Incomplete
* About us - Copyright page

Week 3
------
* Collision Animation
  * When the ball collides with the character, something will happen
* Complete the five leves:
  * Add messages
  * Enable/disable the levels

Incomplete:
* Collision Animation
  * When the ball collides with the character, something will happen

Complete:
* Complete the five leves:
  * Add messages
  * Enable/disable the levels
* Note: the levels do unlock, there are some bugs that need fixing while playing: the character sometimes gets duplicated


Week 4
------
* Level 2 - Balls and Mushrooms
  * Add mushrooms along with balls - but their meaning is reversed - collide with same color mushrooms and avoid different colored balls

Complete
* Collision Animation
  * When the ball collides with the character, something will happen

Week 4
------
Incomplete
* Level 2 - Balls and Mushrooms
  * Add mushrooms along with balls - but their meaning is reversed - collide with same color mushrooms and avoid different colored balls


Week 5
------
* Polish and Testing 

Complete
* Level 2 - Balls and Mushrooms
  * Add mushrooms along with balls - but their meaning is reversed - collide with same color mushrooms and avoid different colored balls

Incomplete
* Polish and Testing 

Week 6
------

* Fix bug: the character sometimes disappears

* Make a list of everything that could move
  * The balls
  * The character
  * Score
  * Lives
  * Timer
* Make a list of every user interaction
  * Buttons
  * Touch to move the character
* Make list of every game object interaction
  * Ball explosion when it collides with character
  * Interaction between the character and a power up
  * when the timer is up, animate character to let the user know a live has been lost

Complete
* Polish and Testing 
* Fix bug: the character sometimes disappears