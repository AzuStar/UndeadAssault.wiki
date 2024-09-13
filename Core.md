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

## Enemies

Enemies will become aggro when player enters their current room.

Aggro enemies will try to pathfind towards the player.

Enemies drop 1 experience on death which is instantly transferred to the player.

Whenever player becomes within attack range of an enemy while they have aggro, enemies will attack using their primary ability.

Whenever player leaves enemies' current room, enemies lose their aggro.

Enemies without aggro are untargetable and unkillable.

Each room has preplaced spawn points where enemies can spawn.

Enemies that spawn select a random spawn point where they can spawn, no restriction whenever enemy spawns at the same spawn point.



## Room
