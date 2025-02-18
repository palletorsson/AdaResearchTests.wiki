Here’s a **GitHub Wiki-style documentation** for all the **helper modules** in Ada Research. This can be copied directly into **GitHub Wiki pages** or used as `.md` files.

---

# 📜 **Helper Modules in Ada Research**
**🛠 Utility scripts for procedural generation, materials, timers, and debugging**

Ada Research includes several **helper modules** to simplify procedural generation, material handling, timers, and debugging. These scripts are designed to be **modular and reusable**, improving **code clarity and maintainability**.

---

## 🏗 **Table of Contents**
1. [[ImageHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#imagehelper)](#imagehelper)
2. [[MaterialHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#materialhelper)](#materialhelper)
3. [[TimerHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#timerhelper)](#timerhelper)
4. [[MeshHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#meshhelper)](#meshhelper)
5. [[GridHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#gridhelper)](#gridhelper)
6. [[DebugHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#debughelper)](#debughelper)
7. [[Array2DHelper](https://chatgpt.com/c/67add44e-4f10-8009-b76e-dc19657b9420#array2dhelper)](#array2dhelper)

---

## 📷 **ImageHelper**
**📌 Purpose:** Handles **image creation, texture conversion, and pixel manipulation**.

### 🛠 **Functions**
#### 🖼 **1. `create_image(width, height, color: Color) -> Image`**
Creates an image of the specified dimensions, filled with a given **background color**.
```gdscript
static func create_image(width: int, height: int, fill_color: Color = Color.BLACK) -> Image:
    var img = Image.create(width, height, false, Image.FORMAT_RGBA8)
    img.fill(fill_color)
    return img
```

#### 📦 **2. `create_texture_from_image(image: Image) -> ImageTexture`**
Converts an **Image** into an **ImageTexture**.
```gdscript
static func create_texture_from_image(img: Image) -> ImageTexture:
    var tex = ImageTexture.new()
    if img.get_data().size() != 0:
        tex.create_from_image(img)
    return tex
```

#### 🖍 **3. `apply_outline(image: Image, outline_color: Color)`**
Adds an **outline effect** around white pixels in an image.
```gdscript
static func apply_outline(image: Image, outline_color: Color = Color(1, 0.2, 0.8, 1)):
    var width = image.get_width()
    var height = image.get_height()

    for y in range(height):
        for x in range(width):
            var color = image.get_pixel(x, y)
            if color == Color(1, 1, 1, 1):  # Check for white pixel
                for dy in range(-1, 2):
                    for dx in range(-1, 2):
                        var nx = x + dx
                        var ny = y + dy
                        if nx >= 0 and ny >= 0 and nx < width and ny < height:
                            var neighbor_color = image.get_pixel(nx, ny)
                            if neighbor_color != Color(1, 1, 1, 1):
                                image.set_pixel(nx, ny, outline_color)
```

---

## 🎨 **MaterialHelper**
**📌 Purpose:** Assigns and updates **materials and textures** for 3D objects.

### 🛠 **Functions**
#### 🎭 **1. `set_material_texture(mesh, tex)`**
Assigns a **texture** to a **ShaderMaterial** or creates a new **StandardMaterial3D**.
```gdscript
static func set_material_texture(mesh: MeshInstance3D, tex: ImageTexture) -> void:
    if mesh.material_override is ShaderMaterial:
        mesh.material_override.set_shader_parameter("texture_albedo", tex)
    else:
        var material = StandardMaterial3D.new()
        material.albedo_texture = tex
        mesh.material_override = material
```

#### 🎨 **2. `assign_unique_material(mesh, tex)`**
Creates a **unique material instance** for a **mesh**, preventing texture sharing.
```gdscript
static func assign_unique_material(mesh: MeshInstance3D, texture: ImageTexture) -> void:
    if not mesh:
        push_error("❌ No mesh provided!")
        return
    
    var new_material = StandardMaterial3D.new()
    new_material.albedo_texture = texture
    mesh.set_surface_override_material(0, new_material)
```

---

## ⏳ **TimerHelper**
**📌 Purpose:** Manages **timers** for delayed execution.

### 🛠 **Functions**
#### 🕒 **1. `set_timer(owner, wait_time, callback, one_shot = false) -> SceneTreeTimer`**
Creates a **timer** that calls `callback` after `wait_time` seconds.
```gdscript
static func set_timer(owner: Node, wait_time: float, callback: Callable, one_shot: bool = false) -> SceneTreeTimer:
    return owner.get_tree().create_timer(wait_time, one_shot).connect("timeout", callback)
```

#### ⏰ **2. `create_timer(owner, wait_time, callback, one_shot = false) -> SceneTreeTimer`**
Same as `set_timer`, but **explicitly starts** the timer automatically.
```gdscript
static func create_timer(owner: Node, wait_time: float, callback: Callable, one_shot: bool = false) -> SceneTreeTimer:
    return set_timer(owner, wait_time, callback, one_shot)
```

---

## 📦 **MeshHelper**
**📌 Purpose:** **Spawns and manages mesh instances.**

### 🛠 **Functions**
#### 🔹 **1. `spawn_mesh_instance(mesh, position, box_size)`**
Duplicates a **mesh** and places it at a specified **position**.
```gdscript
static func spawn_mesh_instance(current_mesh: MeshInstance3D, position: Vector3, box_size: float) -> MeshInstance3D:
    if not current_mesh:
        return null
    var instance = current_mesh.duplicate() as MeshInstance3D
    if instance:
        instance.global_transform.origin = position
    return instance
```

#### 🏗 **2. `create_box_grid(columns, rows, cell_size, material, parent_node)`**
Generates a **grid of box meshes**.
```gdscript
static func create_box_grid(columns: int, rows: int, cell_size: float, material: Material, parent_node: Node) -> Array:
    var cell_list := []
    for x in range(columns):
        for y in range(rows):
            var cell_instance = MeshInstance3D.new()
            var cube_mesh = BoxMesh.new()
            cube_mesh.size = Vector3(cell_size, cell_size, cell_size)
            cell_instance.mesh = cube_mesh

            cell_instance.position = Vector3(
                x * cell_size - (columns * cell_size) / 2.0,
                0,
                y * cell_size - (rows * cell_size) / 2.0
            )
            
            cell_instance.material_override = material
            parent_node.add_child(cell_instance)
            cell_list.append(cell_instance)
            
    return cell_list
```

---

## 🏗 **GridHelper**
**📌 Purpose:** Generates **grid-based positioning and logic**.

### 🛠 **Functions**
#### 🔢 **1. `get_random_grid_position(grid_size, spacing, used_positions, max_boxes) -> Vector3`**
Returns a **random grid position**, ensuring no duplicates.
```gdscript
static func get_random_grid_position(grid_size: int, grid_spacing: float, used_positions: Array, max_boxes: int) -> Vector3:
    if used_positions.size() >= max_boxes:
        return Vector3.ZERO
    while true:
        var x = randi_range(0, grid_size - 1)
        var y = randi_range(0, grid_size - 1)
        var z = randi_range(0, grid_size - 1)
        var grid_position = Vector3(x, y, z)
        if not used_positions.has(grid_position):
            used_positions.append(grid_position)
            return grid_position * grid_spacing
    return Vector3.ZERO
```

---

## 🛠 **DebugHelper**
**📌 Purpose:** Debugging tool for updating **3D labels**.

### 🛠 **Functions**
#### 📝 **1. `update_debug_label(label, message)`**
Updates a **Label3D node** with a debug message.
```gdscript
static func update_debug_label(label: Label3D, message: String) -> void:
    if label:
        label.text = message
```

---

## 🏗 **Array2DHelper**
**📌 Purpose:** Creates and manages **2D arrays**.

### 🛠 **Functions**
#### 🔢 **1. `create_2d_array(width, height, default_value)`**
Creates a **2D array** with a default value.
```gdscript
static func create_2d_array(width: int, height: int, default_value: Variant) -> Array:
    var result = []
    for x in range(width):
        var row = []
        for y in range(height):
            row.append(default_value)
        result.append(row)
    return result
```

---

This documentation is **GitHub Wiki ready**! 🚀 Do you need it as **separate `.md` files** for each helper?