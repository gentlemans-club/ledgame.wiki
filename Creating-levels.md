Creating levels is as easy as using image editing software to draw it. Each pixel represents a cell in the game.
The image format should be PNG with an RGB or RGBA format. Examples can be found in the levels directory. Note that this standard will be extended upon with other types of pixels.

The standard color scheme is as follows. Any color not matching these will be treated as floor.

Type |    Hex    | Notes
------|-----------|-------
Floor | `#000000` | The player can walk on this.
Wall | `#FFFFFF` | The player cannot walk nor pass through this.
Player  | `#0000FF` | It is advised to only have a single pixel of this type. In case of several, a random blue pixel will be chosen. The others will be turned to floor.
Gold  | `#FFD700` |There must be at least one gold pixel in the level, as the completion criteria is for the player to pick up every coin in the level.
Box | `#555555` | Can be moved by the player. Boxes cannot move into other objects such as walls, gold, or other boxes.
Key | `#00AA00` | Can be picked up by the player. Unlocks doors, which also consumes the key.
Door | `#C400C4`  | Can be unlocked by a player with a key. Acts like a wall if the player has no keys.
Teleport 1 | `#FF0000` | Teleports to another cell of type teleport 1. If three or more teleports of the same type is present, the teleport sends the player in a cycle through all of them.
Teleport 2 | `#A05000` | Teleports to another cell of type teleport 2.
Teleport 3 | `#00FFFF` | Teleports to another cell of type teleport 3.