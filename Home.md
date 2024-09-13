## Player Controls

Player looks at the position of the `mouse`, moves with `WASD`.

Player can use roll mechanic to quickly move in the direction he is currently moving by pressing `SPACE`.

Player can use Primary Attack with `left mouse button`.

Player can use Secondary Attack with `right mouse button`.

## Camera

Perspective camera fixed at an RTS angle.

## Player

Player controls a character. Depending on a class, characters have different Primary and Secondary abilities.

All characters have base stats which are adjusted depending on the selected class.

Base stats:

```
ATTACK = 10
HEALTH = 100
MOVEMENT_SPEED = 10
PRIMARY_CDR = 1
SECONDARY_CDR = 1
DAMAGE_REDUCION = 0
DAMAGE_AMPLIFIER = 1
```

When player health reaches 0, they die and all of their progress in the current run is reset.

## Enemies

Enemies will become aggro when player enters their current room.

Aggro enemies will try to pathfind towards the player.

Enemies drop 1 experience on death which is instantly transferred to the player.

Whenever player becomes within attack range of an enemy while they have aggro, enemies will attack using their primary ability.

Whenever player leaves enemies' current room, enemies lose their aggro.

Enemies without aggro are untargetable and unkillable.

Each room has preplaced spawn points where enemies can spawn.

Enemies that spawn select a random spawn point inside a room where they can spawn, no restriction whenever enemy spawns at the same spawn point.

## Room

Room has 25% chance to spawn a healing potion at the centre of the room which restores 30% max hp.

## Floors

To complete a floor player needs to reach a portal, portal is always available to use, even when some enemies are still alive.

Upon completing a floor, player is given a choice of 3 perks.

Player can select one of those perks to keep as a permanent improvement for the current run.

Every 5 floors, there is a boss fight floor, where player has to defeat a powerful boss to progress further.

Boss floor only has a single room.

Boss floor's portals cannot be activated and are not visible unless the boss has been defeated.

Upon completing a floor, a random floor is selected as a new level, but not the one player just completed.

## Extra features

Perks are characters' class specific.

Before the boss room, there is a guaranteed room once where player will be able to visit secret room to gain extra chest containing a random perk. The secret room will unlock when all of the enemies on the entire floor are dead.
