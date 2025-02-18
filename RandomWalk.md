Here’s the documentation formatted in **GitHub Wiki Markdown**:

---

# 📜 Random Walks in Ada Research

## Introduction
A **random walk** is a mathematical and computational concept used to model seemingly random movements in space. It has applications in physics, biology, finance, and procedural content generation. 

In the **Ada Research project**, random walks are used to generate **procedural textures, algorithmic art, and interactive experiences**.

---

## 📌 Principles of Random Walks
A **random walk** is a sequence of steps in which an entity moves in a random direction at each step. The process is commonly used to simulate diffusion, Brownian motion, and self-avoiding paths.

### 🧭 Common Types of Random Walks
Ada Research supports multiple **random walk variations**, each with unique movement behaviors:

1. **Simple Random Walk** – Moves in cardinal directions (up, down, left, right) with equal probability.
2. **Diagonal Random Walk** – Moves in 8 possible directions (includes diagonal movements).
3. **Brownian Motion** – Uses random angles and continuous step sizes for smoother movement.
4. **Fractal Walk** – Introduces branching paths, similar to growing tree-like structures.
5. **Fibonacci Spiral Walk** – Generates a structured spiral path based on the Fibonacci sequence.

Each walk type can be visualized interactively in VR using the **RandomWalk.gd** implementation.

---

## 🛠 Implementation in Ada Research
The **RandomWalk.gd** script defines the logic for generating and updating random walk paths.

### Code Overview

### 🔹 1. Enum for Walk Types
Defines different types of random walks:
```gdscript
enum WalkType {
    SIMPLE,       
    DIAGONAL,    
    BROWNIAN,     
    FRACTAL,      
    FIBONACCI_SPIRAL
}
```

---

### 🔹 2. Main Function: `perform_random_walk()`
Handles step-by-step movement based on the selected walk type.
```gdscript
static func perform_random_walk(
    img: Image, current_position: Vector2, area_size: int, 
    width: int, height: int, walk_type: WalkType, visited_positions: Dictionary = {}, pixel_color: Color = Color.PINK
) -> Vector2:
    match walk_type:
        WalkType.SIMPLE:
            current_position = _simple_random_walk(current_position, area_size, width, height)
        WalkType.DIAGONAL:
            current_position = _diagonal_random_walk(current_position, area_size, width, height)
        WalkType.BROWNIAN:
            current_position = _brownian_motion(current_position, area_size, width, height)
        WalkType.FRACTAL:
            current_position = _fractal_walk(img, current_position, area_size, width, height)
        WalkType.FIBONACCI_SPIRAL:
            current_position = _fibonacci_spiral_walk(current_position, turn_count)

    # Update the pixel position with the selected color
    img.set_pixelv(current_position, pixel_color)

    return current_position
```

---

## 🔄 Random Walk Algorithms
### **1. Simple Random Walk**
Moves randomly in one of four directions.
```gdscript
static func _simple_random_walk(current_position: Vector2, area_size: int, width: int, height: int) -> Vector2:
    var directions = [Vector2.LEFT, Vector2.RIGHT, Vector2.UP, Vector2.DOWN]
    var direction = directions[randi() % directions.size()]
    return _update_position(current_position, direction * area_size, width, height)
```

---

### **2. Diagonal Random Walk**
Includes diagonal movements in the random choices.
```gdscript
static func _diagonal_random_walk(current_position: Vector2, area_size: int, width: int, height: int) -> Vector2:
    var directions = [
        Vector2.LEFT, Vector2.RIGHT, Vector2.UP, Vector2.DOWN,
        Vector2(-1, -1), Vector2(1, -1), Vector2(-1, 1), Vector2(1, 1)
    ]
    var direction = directions[randi() % directions.size()]
    return _update_position(current_position, direction * area_size, width, height)
```

---

### **3. Brownian Motion**
Uses a continuous step size and random angles.
```gdscript
static func _brownian_motion(current_position: Vector2, area_size: int, width: int, height: int) -> Vector2:
    var angle = randf() * TAU  
    var step_size = randf_range(0.5, area_size)  
    var direction = Vector2(cos(angle), sin(angle)) * step_size
    return _update_position(current_position, direction, width, height)
```

---

### **4. Fractal Walk**
Randomly branches to create tree-like patterns.
```gdscript
static func _fractal_walk(img: Image, current_position: Vector2, area_size: int, width: int, height: int) -> Vector2:
    var directions = [Vector2.LEFT, Vector2.RIGHT, Vector2.UP, Vector2.DOWN]
    if randf() < 0.3:  # 30% chance to branch
        for i in range(2):  # Create two branches
            var new_position = current_position + directions.pick_random() * area_size
            perform_random_walk(img, new_position, area_size, width, height, WalkType.FRACTAL)
    else:
        current_position += directions.pick_random() * area_size
    return _update_position(current_position, Vector2.ZERO, width, height)
```

---

### **5. Fibonacci Spiral Walk**
Generates a structured spiral based on the **Fibonacci sequence**.
```gdscript
static func _fibonacci_spiral_walk(current_position: Vector2, step_count: int) -> Vector2:
    var phi = (1 + sqrt(5)) / 2  # Golden ratio
    var angle = step_count * TAU / phi
    var radius = sqrt(step_count)  # Expanding spiral pattern

    var new_x = int(current_position.x + cos(angle) * radius)
    var new_y = int(current_position.y + sin(angle) * radius)

    return Vector2(new_x, new_y)
```

---

## 🔧 Helper Functions
### Ensuring Movement Stays in Bounds
```gdscript
static func _update_position(current_position: Vector2, movement: Vector2, width: int, height: int) -> Vector2:
    current_position += movement
    current_position.x = clamp(current_position.x, 0, width - 1)
    current_position.y = clamp(current_position.y, 0, height - 1)
    return current_position
```

---

## 🎨 Visualization in VR
The **RandomWalk Manager** applies the random walk results to an interactive **3D panel** inside the VR environment.

```gdscript
func _on_Timer_timeout():
    # Perform the selected random walk
    current_position = RandomWalk.perform_random_walk(
        img, current_position, area_size, width, height, chosen_walk_type, visited_positions, pixel_color
    )

    # Update the texture
    texture.set_image(img)
    MaterialHelper.update_texture_material(mesh_instance, texture)
```

---

## 🔁 Resetting the Walk After 30 Seconds
To prevent infinite movement, the random walk **resets after 30 seconds**.

```gdscript
func _reset_walk():
    img.fill(background_color)  # Clear the image
    current_position = Vector2(width / 2, height / 2)  # Reset to center
    visited_positions.clear()
```

A **timer automatically resets** the walk:
```gdscript
reset_timer = TimerHelper.create_timer(self, 30.0, Callable(self, "_reset_walk"))
```

---

## 📌 Future Improvements
- **More procedural algorithms**: Implement **L-systems**, **Markov Chains**, or **Wave Function Collapse**.
- **Integration with AI**: Use **reinforcement learning** to guide procedural growth.
- **Custom walk parameters**: Allow users to define step size, direction bias, or hybrid walks.

---

## 📜 Conclusion
The **random walk system** in Ada Research is a **powerful procedural generation tool**. Whether used for **visual art, simulations, or VR interactions**, it provides **unpredictable yet structured movement patterns**.

Would you like this uploaded directly as a `.md` file for easy addition to the **GitHub Wiki**? 🚀