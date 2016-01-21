# Game Design Document

## Objective 
A chicken is crossing a busy road. Lay eggs for points while staying on the road and avoiding enemies.

## Gameplay Mechanics
The game is a top down scrolling mobile game.  The world contains the chicken (player), enemies, food, and boost power ups. The chicken must keep up with camera by getting food and power ups. Laying eggs stops the chicken, but is needed for points.

## Level Design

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