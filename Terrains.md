There are three kinds of terrains: ***grass***, ***bush***, ***wall***. They have different move costs and features.

- *Grass*

  ![grass](https://github.com/czs108/Chase-AI/blob/main/src/res/grass.png)

  A grass tile has 1 unit of move cost by default.

- *Bush*

  ![bush](https://github.com/czs108/Chase-AI/blob/main/src/res/bush.png)

  A bush tile has 10 units of move cost by default.

  If a role moves onto a bush tile, it will be trapped and ***lose the next move chance***.

- *Wall*

  ![stone-wall](https://github.com/czs108/Chase-AI/blob/main/src/res/stone-wall.png)

  ![wooden-wall](https://github.com/czs108/Chase-AI/blob/main/src/res/wooden-wall.png)

  A wall tile cannot be passed through.

When a role moves, it will consider the cost of different terrains and avoid bushes, as the *blue* path shows.

![avoid-bush](https://github.com/czs108/Chase-AI/blob/main/docs/images/avoid-bush.png)

### Black Fog

At first, the enemy knows *nothing* about terrains except its current position. The terrain of the complete map will be displayed according to the enemy's exploration. Unknown tiles are displayed as below:

![plain](https://github.com/czs108/Chase-AI/blob/main/src/res/plain.png)

The movement might fail because of occupation or invalid positions. The enemy can get the cause of failure and ***memorize terrains***. Some action strategies can use terrain information.

```python
class Occupy(Enum):
    # No occupation.
    NONE = auto()
    # The position is invalid.
    INVALID = auto()
    # The position is a wall.
    WALL = auto()
    # The position is occupied by a role.
    ROLE = auto()
```