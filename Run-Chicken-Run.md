# Game Design Document

## Objective 
A chicken is crossing a busy road. Lay eggs for points while staying on the road and avoiding enemies.

## Gameplay Mechanics
The game is a top down scrolling mobile game.  The world contains the chicken (player), enemies, food, and boost power ups. The chicken must keep up with camera by getting food and power ups. Laying eggs stops the chicken, but is needed for points.

## Level Design
The level is an endless road. Food, Boosts, and Enemies/Blocks are generated as the chicken walks. The level is a play on "Why Did the Chicken Cross the Road?" jokes. The Game Over scene presents the user with a score, high score, and randomly generated answer to the joke. 

## Technical

### Controls
* Accelerometer
    * Control X-position by tilting mobile device
* Touch
    * Lay Eggs (for points)

### Scenes
* Main Menu
* Gameplay
* Game Over

### Classes/CCBs.
* Scenes 
    * Gameplay
* Nodes/Sprites
    * Entity
        * Chicken
    * World Object
        * Food
        * Boost
        * Enemy (Car, Blocks, ...)

## MVP Milestones
### Week 1 (January 2016)
* Implement Top Down Side Scroller Physics
    * Endless scrolling
* Implement Player Controls
    * Accelerometer X movement
### Week 2 (January 2016)

### Week 3 (January 2016)
### Week 4 (January 2016)
