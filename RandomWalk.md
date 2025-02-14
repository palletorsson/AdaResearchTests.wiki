# Random Walk

## Overview
A **random walk** is a mathematical concept that describes a path consisting of a succession of random steps. It is widely used in various fields, including physics, biology, economics, and computer science. In **Ada Research**, the random walk is implemented as an **algorithmic exploration** of emergent patterns in movement and simulation.

## How It Works
A random walk consists of:
- A starting position (e.g., the center of a grid).
- A **random direction** chosen at each step.
- A **step size** that determines how far it moves.
- **Boundaries** to prevent out-of-bounds movement.

Each step follows this simple rule:
1. Pick a **random direction** (e.g., up, down, left, right).
2. Move a **fixed step size** in that direction.
3. If movement exceeds boundaries, **constrain** the position.



## **Random Walk in the Ada Research Game**
In the **Ada Research** game, the random walk is used to:
- Generate **dynamic movement** for objects.
- Simulate **procedural textures and noise patterns**.
- Create **self-organizing behaviors** in environments.

### **🔹 Godot Implementation**
This is the core function for the **random walk algorithm** in the game:
```gdscript
extends Object

class_name RandomWalkHelper

static func perform_random_walk(img: Image, current_position: Vector2, width: int, height: int, area_size: int):
    var direction = Vector2(randi_range(-1, 1), randi_range(-1, 1))
    if direction.length_squared() == 0:
        return current_position  

    current_position += direction * area_size
    current_position.x = int(current_position.x / area_size) * area_size
    current_position.y = int(current_position.y / area_size) * area_size
    current_position.x = clamp(current_position.x, 0, width - area_size)
    current_position.y = clamp(current_position.y, 0, height - area_size)

    for x in range(area_size):
        for y in range(area_size):
            var px = int(current_position.x + x)
            var py = int(current_position.y + y)
            if px < width and py < height:
                img.set_pixel(px, py, Color.WHITE if (x + y) % 2 == 0 else Color.PINK)

    return current_position


## **Random Walk in the Ada Research Game**
In the **Ada Research** game, the random walk is used to:
- Generate **dynamic movement** for objects.
- Simulate **procedural textures and noise patterns**.
- Create **self-organizing behaviors** in environments.

### **🔹 Godot Implementation**
This is the core function for the **random walk algorithm** in the game:
```gdscript
extends Object

class_name RandomWalkHelper

static func perform_random_walk(img: Image, current_position: Vector2, width: int, height: int, area_size: int):
    var direction = Vector2(randi_range(-1, 1), randi_range(-1, 1))
    if direction.length_squared() == 0:
        return current_position  

    current_position += direction * area_size
    current_position.x = int(current_position.x / area_size) * area_size
    current_position.y = int(current_position.y / area_size) * area_size
    current_position.x = clamp(current_position.x, 0, width - area_size)
    current_position.y = clamp(current_position.y, 0, height - area_size)

    for x in range(area_size):
        for y in range(area_size):
            var px = int(current_position.x + x)
            var py = int(current_position.y + y)
            if px < width and py < height:
                img.set_pixel(px, py, Color.WHITE if (x + y) % 2 == 0 else Color.PINK)

    return current_position
