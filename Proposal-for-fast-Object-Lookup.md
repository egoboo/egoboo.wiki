# QuadTree for Object Space Paritioning

### Proposal
Rewrite the fast lookup for location of Objects using the QuadTree data structure for spatial paritioning. This same unified data structure can be used by the following subsystems:
- Physics (collision detection, grabbing items)
- AI (search for nearby enemies, items, etc.)
- Graphics (determining visible Objects in viewport)
- A* Pathfinding (avoid collision with scenery)

Furthermore we would have two different QuadTrees. One for _scenery objects_ (trees, furniture, doors, pillars, etc.) and one for regular objects (characters, items, monsters). A Scenery object is defined by the following criteria:

1. It is marked as invulnerable

2. Has zero movement speed

3. Is not an item

### Reasoning
It makes sense to divide between scenery and regular objects because more than half of the game objects can be scenery objects and very often you want to iterate through all non-scenery objects. For example, scenery objects cannot collide with each other, which radically reduces the amount of object-object collision we need to check.

Furthermore AI rarely want to loop through scenery objects. Scenery objects have the added benefit that they rarely change their position (if ever) so this QuadTree is very static and rarely needs sorting.

### Algorithm Description
Wikipedia link: http://en.wikipedia.org/wiki/Quadtree

![QuadTree Image](http://upload.wikimedia.org/wikipedia/commons/thumb/8/8b/Point_quadtree.svg/450px-Point_quadtree.svg.png)