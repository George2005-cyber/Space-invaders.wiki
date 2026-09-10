Welcome to the Space-invaders wiki!

Alien Formation and Behavior

This document covers the implementation of the alien formation and behaviour requirement for the Space Invaders project.

1. Alien Grid Formation

The alien fleet is created in `Game.create_aliens()`. A 5×11 grid (55 aliens total) is generated using nested loops, with each alien's `x`/`y` position calculated from its row and column index using a fixed 55px spacing.

Alien type is assigned based on row:
 Row 0 → type 3
 Rows 1–2 → type 2
 Rows 3–4 → type 1

This type value later drives the scoring system (`alien.type * 100`), so aliens in the top row are worth the most points. The `offset` parameter shifts the entire grid so it stays centred within the playing field border.

 2. Formation Movement & Edge Detection

The fleet moves as a single unit each frame via `aliens_group.update(direction * speed)`. Each individual `Alien.update()` simply applies the given x-offset — direction is decided at the formation level, not by the sprite itself.

An edge check runs every frame across all alien sprites:
-If any alien's right edge passes the screen boundary, or its left edge passes 0, the formation's direction is reversed.
- `alien_move_down(2)` is then called, which shifts every alien in the group down by 2px — recreating the classic Space Invaders "step down and reverse" pattern.
3. Speed Scaling

`self.alien_speed` starts at 1 and increases by 0.1 each time an alien is destroyed (handled in `check_for_collisions`). This produces a dynamic difficulty curve: as the fleet shrinks, the remaining aliens move faster, rather than difficulty scaling on a fixed timer.

 4. Randomised Firing

`alien_shoot_laser()` uses `random.choice()` to pick one live alien from the group to fire downward (`Laser(..., -6, ...)`). This is triggered on a repeating timer event (`SHOOT_LASER`, every 300ms) set up in `main.py`, giving unpredictable, independent alien fire rather than a fixed pattern.

5. Mystery Ship (Bonus Formation Element)

The `Mysteryship` spawns from a random edge of the screen, travels laterally at a fixed speed, and destroys itself once off-screen. It is worth 500 points on hit — a higher-value, secondary moving target that extends the core alien behaviour requirement.

[Programming documentation.pptx](https://github.com/user-attachments/files/32055379/Programming.documentation.pptx)
