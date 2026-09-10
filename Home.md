Space Invaders – Documentation and Testing

• Introduction
• For this project, we worked as a group to develop a playable version of the classic Space Invaders game 
using Python and Pygame. The aim was to create a working game while applying the programming 
concepts we learned, including classes, objects, functions, collision detection, sprite groups, event 
handling and game loops.
• We divided the development into different sections so that each member of the group could work on 
specific parts of the game, such as the player, aliens, lasers and obstacles. We then combined our work 
using GitHub and tested the complete game together.
• This documentation explains how the main parts of our game work, how we structured the code, how the 
game loop controls the gameplay, and how we tested and fixed problems during development. It also 
explains some of the bugs we found and the changes we made to improve the final game.

Game Structure
• We created our Space Invaders game using Python and Pygame. The code is split into different classes, 
including Game, Alien, Spaceship, Laser, Obstacle, and Mysteryship. We separated the code into different files 
so that each person in the group could work on their own part without causing too many conflicts when 
combining our work.
• The Game class controls most of the main game features. In its __init__ method, we set up important variables 
such as:
• self.lives = 3 – gives the player three lives at the start of the game.
• self.score and self.highscore – keep track of the player's score and saved high score.
• self.alien_direction – controls which direction the aliens are moving.
• self.run – controls whether the game is currently running or paused after game over.
• We used Pygame's sprite.Group for the aliens, lasers, obstacles and spaceship instead of using normal Python 
lists. This made it easier to update, draw and check collisions between multiple sprites without having to write 
the same loops repeatedly.
• The aliens are created in create_aliens(). They are arranged in a 5 × 11 grid, with different alien types on each 
row. The top row uses type 3, the next two rows use type 2, and the remaining rows use type 1. This also gives the 
different aliens different point values, similar to the original Space Invaders game.
• The obstacles are created in create_obstacle(). Four barriers are placed across the screen, and each barrier is 
made up of smaller blocks. These blocks can be destroyed when they are hit by lasers.

Game Loop
• The main game loop is in main.py and runs using while True:. The game is limited to 60 frames per second 
using clock.tick(60).
• Each frame of the game mainly involves four stages:
• Handling events
• Updating the game objects
• Drawing the game
• Adjusting the difficulty

Event Handling
• We use pygame.event.get() to detect things happening in the game. This includes closing the window, pressing keys and the two custom timers used for the game.
• SHOOT_LASER controls when an alien randomly fires a laser, while MYSTERYSHIP controls 
when the mystery ship appears.
• These events also check the value of game.run, so the game does not continue spawning or 
firing objects after the player has lost.
Updating Positions
• The move_aliens() method controls the movement of the alien group. The aliens move from side to 
side and change direction when they reach the edge of the screen. When they reach an edge, they 
also move down slightly using alien_shoot_down().
• Lasers are updated every frame as well. When a laser leaves the screen or hits something, it is 
removed from the relevant sprite group.

Drawing The Game
• The different parts of the game are drawn onto the screen in a specific order:
• Background
• Obstacles
• Aliens
• Lasers
• Spaceship
• HUD
• The HUD is drawn last so that the score, high score and lives are visible on top of the game 
rather than being covered by sprites.

Difficulty Scaling
• One of our requirements was to make the game 
become more difficult as the player destroys alien
• We used the number of aliens remaining in 
self.alien_group to control their speed. As aliens are 
destroyed, the size of the group decreases, which 
causes the aliens to move faster.
• This means that the game gradually becomes harder 
instead of staying at the same difficulty throughout 
the whole game.

Testing 
• Most of our testing was done by actually playing the game and checking both what 
happened on screen and what was happening internally. We also used print() 
statements in the terminal when we needed to check values such as the number of lives.
• Collision Detection
• We tested collisions by firing lasers at aliens and obstacles. We also tested what 
happened when an alien laser hit the spaceship.
• We checked that:
• The correct sprite was removed after a collision.
• The player's score increased when an alien was destroyed.
• Obstacles were damaged or removed when hit.
• A player's life was removed when they were hit.
• Lives and Game Over
• We tested the lives system by deliberately allowing the spaceship to be hit three times. 
We checked that the number of lives decreased correctly and reached zero.
• When the player reaches zero lives, the game should stop running rather than closing 
completely.
Bug Found – Indentation Error
• During testing, we found an indentation error in game.py. The game_over() and reset() methods had 
accidentally been placed inside check_for_collision() instead of being at the same level as the other 
methods in the Game class.
• Because Python uses indentation to determine which code belongs inside a method or class, this meant 
that game_over() and reset() were not being recognised as normal methods of the Game class.
• When the player's lives reached zero, the program tried to call self.game_over(), but Python could not find 
the method. This caused an AttributeError and the game crashed in the terminal instead of stopping 
correctly.
• We found the problem by following the error message to the line where self.game_over() was called and 
then checking the indentation around the methods.
• We fixed this by moving game_over() and reset() back to the correct indentation level so that they were 
properly part of the Game class.
Second Bug Found – Method Name
• While fixing the first problem, we also noticed another issue in reset().
• The method was calling:
• self.create_obstacles()
• However, the actual method was named:
• create_obstacle()
• The extra s meant that Python would not find the method and would cause another error when reset() 
was called.
• We changed the call to match the actual method name

Development Process
• We worked on the project using a shared GitHub repository. We divided the game into different parts so 
that each member of the group could work on different classes and features.
• We used GitHub commits to keep track of our progress and to make it easier to identify when changes 
were made. Some of our commits included:
• [changed mystery ship position]
• [merged branch ‘main’]
• [created obstacles]
• Working this way allowed us to combine our code and identify problems when testing the full game.
• One example was the indentation error in game.py. Because we were regularly testing and updating the 
project, we were able to identify the error when the game crashed and fix it without having to rewrite the 
whole game.

Conclusion
Overall, developing our Space Invaders game gave us the opportunity to apply the 
programming concepts we learned in a practical project. We were able to use Python and Development Process
Overall, developing our Space Invaders game gave us the opportunity to apply the 
programming concepts we learned in a practical project. We were able to use Python and 
Pygame to create a working game with features such as player movement, alien movement, 
shooting, collisions, obstacles, lives, scoring and increasing difficulty.
• Working as a group also helped us understand the importance of organising code and 
using GitHub to manage different parts of the project. Testing the game allowed us to find 
and fix problems, including the indentation error and the incorrect method name in reset().
• Although there are still areas that could be improved, such as adding more automated 
testing and refining some of the game mechanics, we were able to meet the main 
requirements of the project and produce a playable version of Space Invaders. The project 
also improved our understanding of how different parts of a program can work together to 
create a complete application.





