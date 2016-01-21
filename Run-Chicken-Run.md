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
    * Accelerometer X-Position movement

### Week 2 (January 2016)
* Add Food, Boost, and Enemy/Block Sprites
* Implement Lay Egg functionality
* Tweak game difficulty/physics
* Implement HUD

### Week 3 (January 2016)
* Create Scene Transitions and Animations
    * Road continues moving before and after gameplay
* Tweak GameState within Gameplay class
* Add high score
* Rotate Chicken with tilt
* Add bar to track egg laying progress
* Display randomly generate joke answer at Game Over

### Week 4 (January 2016)
* Add social network feature
* Add advertising
* Add Game Center integration
* Refine endless level generation (enemies, food, boost, etc.)
* Refine difficulty

### Week 5 (February 2016)
* Write App Store description
* Determine what polish is necessary before release
* Integrate Mixpanel Analytics
* Screenshots
