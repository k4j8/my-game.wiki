The goal of this page is to provide an in-depth explanation of the game's mechanics.

# Game mechanics

## Hero
Hero takes input from the player and then casts a ray in that direction and along both adjacent axes if the direction was an angle. Next, the following steps are executed in this order:
1. If no rays hit, the hero moves in the direction.
2. If only a horizontal ray hits, the hero will try to move vertically.
3. If only a vertical ray hits, the hero will try to move horizontally.
4. The hero doesn't move.

As a result of this order, holding down a horizontal and vertical direction while both paths are available but the diagonal is not will result in the hero taking the vertical path.

## Enemies
Enemies are currently set to follow the wall on their left. Enemy movement is determined by a list consisting of the following vectors in this order: `right, down, left, up`. Enemies will try to move in the direction one item earlier in the list than they are currently moving. Should that fail, they then try to move in the next direction in the list until a valid path is found.

For example, if an enemy is moving down, it will keep checking for hallways on the right because `right` comes before `down` in the list. If it finds a hallway on the right, it will take it and begin checking for hallways going up (`up` is before `right` due to looping). If it reaches a dead end while traveling right, it will try to move down (and fail) and then try left (and succeed). Now the enemy is moving left while searching for hallways that are down (`down` is before `left`).