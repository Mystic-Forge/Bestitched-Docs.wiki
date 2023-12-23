# Bestitched
Rogue-like survival game where you start in a chunk of land with nothing but an unpowered portal. You start with an exploration token. Each time you spend an exploration token to uncover a new chunk of land a wave on enemies will spawn from the boundaries of the explored map. Uncovering land is required to locate generators and shops. Generators need to be connected to the portal to progress. Shops will provide new items and buffs to help with the waves of enemies.

## Environment Conditions
### Night time
You'll need lighting infrastructure to progress outwards.

### Rain
- Movement is slowed.
- Perhaps some unique enemies?

### Quicksand

## Resources
### Buttons
A generic drop from most structures and enemies. Used as currency

### Soul
A fuel source for various structures.

### Thread
A generic building resource.

### Wood

### Cogs

### Crystal

## Recipes
### Conveyor belt
Transports items.
- 1 Wood
- 1 Thread

### Soul pipes
Transports soul
- 1 Cog

### Soulflame torch
Takes soul and produces light, uncovering fog.
- 1 Wood
- 1 Soul

### Small Lamp
Takes power through pilons and produces light, uncovering mroe fog than a soulflame torch.
- 3 Wood
- 1 Crystal

### Power Generator
- Takes soul through pipes and produces electricity that can be connected with pilons

## Events
### Earthquakes
Structures will be damaged or destroyed at random

### Lightning


### Horde

### Solar Eclipse

# Prototype
1. ~~Procedural chunk generation~~
1. ~~Fog of war~~
1. ~~Player controller~~
1. ~~Item pickup~~
1. ~~Enemies~~
1. ~~Combat~~
1. ~~Death~~
1. ~~Collectable resources~~
1. ~~Profiling system~~
1. ~~Portal at spawn~~
1. ~~Structure generation~~
1. ~~Build mode~~
1. Building resources
1. 
1. Random generators
1. Wires, conveyors, pipes, etc...
1. Working portal
1. Audio System

### Enemy spawning
- Idly as fog is unveiled
- When enough fog is unveiled a wave spawns
- Every so often a wave will spawn
- Enemies spawn away from you idly

### Bugs
- Spamming attack keeps arm up for a long time
- Targetting self causes big problem
- Sometimes the fog looks super broken :(

### Controls
- Move - WASD
- Jump - Space
- Roll - Shift
- Light Attack - L-Click
- Heavy Attack - R-Click
- Select Enemy/Structure - Ctrl + L-Click
- Cycle Selected Enemies - Ctrl + Scroll
- Toggle Build Mode - B
- Build Menu - Tab
