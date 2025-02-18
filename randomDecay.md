<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is an example of how you could document your <strong>RandomDecayObjects</strong> script in Markdown, suitable for a GitHub Wiki or README. Feel free to modify headings and formatting to match your project’s style.</p>
<hr>
<h1>RandomDecayObjects.gd</h1>
<p><strong>Script Purpose</strong><br>
This script instantiates a 2D grid of objects (e.g., small pyramids) on a “grab_paper” node. While the paper is grabbed, each frame applies a “decay” effect to one randomly selected object, adding a small random rotation and position offset.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#script-overview">Script Overview</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#properties">Properties</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#node-references">Node References</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#internal-state">Internal State</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#methods">Methods</a>
<ul>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#ready">_ready()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#process">_process()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#create_grid">create_grid()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#instantiate_grid_element">_instantiate_grid_element(x, z)</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#decay">_decay()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#apply_random_change">_apply_random_change(element)</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random_rotation_step">_random_rotation_step()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random_position_step">_random_position_step()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#on_grab_paper_grabbed">_on_grab_paper_grabbed()</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#on_grab_paper_dropped">_on_grab_paper_dropped()</a></li>
</ul>
</li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#how-it-works">How It Works</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#usage-notes">Usage Notes</a></li>
</ol>
<hr>
<pre><code class="language-gdscript">extends Node3D

# --- Exported Variables ---
@export var grid_size: Vector2i = Vector2i(9, 9)  # Dimensions of the grid
@export var spacing: float = 0.021               # Distance between grid elements
@export var object_scene: PackedScene            # Base form scene (e.g. prism)
@export var offset: float = 0.085                # Additional offset for positioning

# --- Node References ---
@onready var label3D: Label3D = $Label3D
@onready var grab_paper = $GrabPaper

var decay_on = false

# --- Internal State ---
var grid_elements: Array[Node3D] = []

# --- Initialization ---
func _ready():
    create_grid()

func _process(delta: float) -&gt; void:
    if decay_on:
        _decay()

# --- Grid Creation Helpers ---
func create_grid() -&gt; void:
    for x in range(grid_size.x):
        for z in range(grid_size.y):
            var element = _instantiate_grid_element(x, z)
            grid_elements.append(element)

func _instantiate_grid_element(x: int, z: int) -&gt; Node3D:
    var instance = object_scene.instantiate()
    instance.position = Vector3(x * spacing - offset, 0, z * spacing - offset)
    instance.rotation_degrees = Vector3.ZERO
    grab_paper.add_child(instance)
    return instance

# --- Random Change Helpers ---
func _apply_random_change(element: Node3D) -&gt; void:
    element.rotation_degrees += _random_rotation_step()
    element.position += _random_position_step()

func _random_rotation_step() -&gt; Vector3:
    return Vector3(0, 0, randf_range(-1, 1))

func _random_position_step() -&gt; Vector3:
    return Vector3(randf_range(-0.001, 0.001), randf_range(-0.001, 0.001), 0)

# --- Grab Signal Handler ---
func _decay() -&gt; void:
    if grid_elements.size() &gt; 0:
        var random_index = randi() % grid_elements.size()
        var element = grid_elements[random_index]
        _apply_random_change(element)
        label3D.text = "Changed element " + str(random_index)
    else:
        label3D.text = "No element to Change"

func _on_grab_paper_grabbed(pickable: Variant, by: Variant) -&gt; void:
    decay_on = true

func _on_grab_paper_dropped(pickable: Variant) -&gt; void:
    decay_on = false
</code></pre>
<hr>
<h2>Script Overview</h2>
<p>This script is designed to create a 2D grid of objects on a “paper” surface, then apply random “decay” transformations (small position and rotation changes) while the paper is being grabbed.</p>
<hr>
<h2>Properties</h2>

Property | Type | Default | Description
-- | -- | -- | --
grid_size | Vector2i | Vector2i(9, 9) | The number of columns (x) and rows (z) in the grid.
spacing | float | 0.021 | The space between grid elements along the x and z axes.
object_scene | PackedScene | (none) | The scene (e.g., a small pyramid) to be instantiated in each grid cell.
offset | float | 0.085 | A positional offset applied to each cell’s position.


<hr>
<h2>Node References</h2>
<ul>
<li><strong>label3D</strong>: A <code inline="">Label3D</code> node used to display debug information or status messages about the current decay action.</li>
<li><strong>grab_paper</strong>: A node that can be grabbed by the user. When grabbed, the script sets <code inline="">decay_on = true</code> to start the random decay process.</li>
</ul>
<hr>
<h2>Internal State</h2>
<ul>
<li><strong>decay_on</strong>: A <code inline="">bool</code> that tracks whether random decay is active. It’s set to <code inline="">true</code> when the paper is grabbed, and <code inline="">false</code> when dropped.</li>
<li><strong>grid_elements</strong>: An <code inline="">Array[Node3D]</code> storing references to each instantiated object in the grid. Used for selecting a random element to decay.</li>
</ul>
<hr>
<h2>Methods</h2>
<h3>_ready()</h3>
<p>Called once when the node enters the scene tree. Invokes <code inline="">create_grid()</code> to instantiate the grid of objects.</p>
<h3>_process(delta: float)</h3>
<p>Runs every frame. If <code inline="">decay_on</code> is <code inline="">true</code>, calls <code inline="">_decay()</code> to randomly decay one grid element per frame.</p>
<h3>create_grid()</h3>
<p>Generates the 2D grid by looping through <code inline="">grid_size.x</code> and <code inline="">grid_size.y</code>. For each grid cell, calls <code inline="">_instantiate_grid_element()</code> and adds the resulting object to <code inline="">grid_elements</code>.</p>
<h3>_instantiate_grid_element(x: int, z: int) -&gt; Node3D</h3>
<p>Creates a new instance of <code inline="">object_scene</code>, positions it according to <code inline="">(x * spacing - offset, 0, z * spacing - offset)</code>, and adds it as a child of <code inline="">grab_paper</code>.</p>
<h3>_decay()</h3>
<p>Randomly selects an element from <code inline="">grid_elements</code> and applies <code inline="">_apply_random_change()</code>. Displays the changed element’s index in <code inline="">label3D</code>.</p>
<h3>_apply_random_change(element: Node3D)</h3>
<p>Applies a small random rotation and position offset to the given <code inline="">element</code>. Internally calls <code inline="">_random_rotation_step()</code> and <code inline="">_random_position_step()</code>.</p>
<h3>_random_rotation_step() -&gt; Vector3</h3>
<p>Generates a random Vector3 for rotation, in this case only affecting the Z-axis by <code inline="">randf_range(-1, 1)</code>.</p>
<h3>_random_position_step() -&gt; Vector3</h3>
<p>Generates a small random Vector3 for position offsets, in this case only affecting X and Y by <code inline="">randf_range(-0.001, 0.001)</code>.</p>
<h3>_on_grab_paper_grabbed(pickable: Variant, by: Variant)</h3>
<p>Signal callback invoked when the player grabs the <code inline="">grab_paper</code>. Sets <code inline="">decay_on = true</code>, enabling decay each frame in <code inline="">_process()</code>.</p>
<h3>_on_grab_paper_dropped(pickable: Variant)</h3>
<p>Signal callback invoked when the player drops the <code inline="">grab_paper</code>. Sets <code inline="">decay_on = false</code>, disabling decay.</p>
<hr>
<h2>How It Works</h2>
<ol>
<li>
<p><strong>Initialization</strong></p>
<ul>
<li>On <code inline="">_ready()</code>, <code inline="">create_grid()</code> instantiates a grid of objects. Each object is placed on the <code inline="">grab_paper</code> node, offset in a grid pattern.</li>
</ul>
</li>
<li>
<p><strong>Decay Activation</strong></p>
<ul>
<li>When the user grabs the paper (<code inline="">_on_grab_paper_grabbed</code>), <code inline="">decay_on</code> becomes <code inline="">true</code>. Each frame, <code inline="">_process(delta)</code> sees that <code inline="">decay_on</code> is <code inline="">true</code> and calls <code inline="">_decay()</code>.</li>
</ul>
</li>
<li>
<p><strong>Random Decay</strong></p>
<ul>
<li><code inline="">_decay()</code> picks a random element from <code inline="">grid_elements</code>. It calls <code inline="">_apply_random_change()</code>, which applies a small rotation and positional “jitter.” This continues until the user drops the paper.</li>
</ul>
</li>
<li>
<p><strong>Stopping Decay</strong></p>
<ul>
<li>Dropping the paper (<code inline="">_on_grab_paper_dropped</code>) sets <code inline="">decay_on = false</code>, so <code inline="">_process(delta)</code> no longer calls <code inline="">_decay()</code>, and the objects remain in their current state.</li>
</ul>
</li>
</ol>
<hr>
<h2>Usage Notes</h2>
<ul>
<li><strong>Customizing Decay</strong>
<ul>
<li>Adjust the ranges in <code inline="">_random_rotation_step()</code> and <code inline="">_random_position_step()</code> for different decay intensities.</li>
</ul>
</li>
<li><strong>Grid Size &amp; Spacing</strong>
<ul>
<li>Increase or decrease <code inline="">grid_size</code> to create a larger or smaller array of objects.</li>
<li>Modify <code inline="">spacing</code> to control how tightly objects are packed.</li>
</ul>
</li>
<li><strong>Offset</strong>
<ul>
<li>If you prefer the grid centered around <code inline="">(0,0,0)</code>, adjust or remove <code inline="">offset</code>.</li>
</ul>
</li>
<li><strong>Objects</strong>
<ul>
<li>Replace <code inline="">object_scene</code> with any 3D scene you want to spawn in a grid (e.g., cubes, custom meshes, etc.).</li>
</ul>
</li>
</ul>
<hr>
<p>This Markdown file can be placed directly into a GitHub Wiki or a README to document how the <strong>RandomDecayObjects</strong> script works in your project.</p></body></html><!--EndFragment-->
</body>
</html>Below is an example of how you could document your **RandomDecayObjects** script in Markdown, suitable for a GitHub Wiki or README. Feel free to modify headings and formatting to match your project’s style.

---

# RandomDecayObjects.gd

**Script Purpose**  
This script instantiates a 2D grid of objects (e.g., small pyramids) on a “grab_paper” node. While the paper is grabbed, each frame applies a “decay” effect to one randomly selected object, adding a small random rotation and position offset.

---

## Table of Contents
1. [[Script Overview](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#script-overview)](#script-overview)  
2. [[Properties](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#properties)](#properties)  
3. [[Node References](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#node-references)](#node-references)  
4. [[Internal State](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#internal-state)](#internal-state)  
5. [[Methods](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#methods)](#methods)  
   - [\[_ready()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#ready)](#ready)  
   - [\[_process()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#process)](#process)  
   - [create\_grid()](#create_grid)  
   - [\_instantiate\_grid\_element(x, z)](#instantiate_grid_element)  
   - [\_decay()](#decay)  
   - [\_apply\_random\_change(element)](#apply_random_change)  
   - [\_random\_rotation\_step()](#random_rotation_step)  
   - [\_random\_position\_step()](#random_position_step)  
   - [\_on\_grab\_paper\_grabbed()](#on_grab_paper_grabbed)  
   - [\_on\_grab\_paper\_dropped()](#on_grab_paper_dropped)  
6. [How It Works](#how-it-works)  
7. [Usage Notes](#usage-notes)

---

```gdscript
extends Node3D

# --- Exported Variables ---
@export var grid_size: Vector2i = Vector2i(9, 9)  # Dimensions of the grid
@export var spacing: float = 0.021               # Distance between grid elements
@export var object_scene: PackedScene            # Base form scene (e.g. prism)
@export var offset: float = 0.085                # Additional offset for positioning

# --- Node References ---
@onready var label3D: Label3D = $Label3D
@onready var grab_paper = $GrabPaper

var decay_on = false

# --- Internal State ---
var grid_elements: Array[Node3D] = []

# --- Initialization ---
func _ready():
    [create_grid()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#create_grid)

func _process(delta: float) -> void:
    if decay_on:
        _decay()

# --- Grid Creation Helpers ---
func create_grid() -> void:
    for x in range(grid_size.x):
        for z in range(grid_size.y):
            var element = [_instantiate_grid_element(x, z)](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#instantiate_grid_element)
            grid_elements.append(element)

func _instantiate_grid_element(x: int, z: int) -> Node3D:
    var instance = object_scene.instantiate()
    instance.position = Vector3(x * spacing - offset, 0, z * spacing - offset)
    instance.rotation_degrees = Vector3.ZERO
    grab_paper.add_child(instance)
    return instance

# --- Random Change Helpers ---
func _apply_random_change(element: Node3D) -> void:
    element.rotation_degrees += _random_rotation_step()
    element.position += _random_position_step()

func _random_rotation_step() -> Vector3:
    return Vector3(0, 0, randf_range(-1, 1))

func _random_position_step() -> Vector3:
    return Vector3(randf_range(-0.001, 0.001), randf_range(-0.001, 0.001), 0)

# --- Grab Signal Handler ---
func [_decay()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#decay) -> void:
    if grid_elements.size() > 0:
        var random_index = randi() % grid_elements.size()
        var element = grid_elements[random_index]
        [_apply_random_change(element)](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#apply_random_change)
        label3D.text = "Changed element " + str(random_index)
    else:
        label3D.text = "No element to Change"

func _on_grab_paper_grabbed(pickable: Variant, by: Variant) -> void:
    decay_on = true

func _on_grab_paper_dropped(pickable: Variant) -> void:
    decay_on = false
```

---

## Script Overview
This script is designed to create a 2D grid of objects on a “paper” surface, then apply random “decay” transformations (small position and rotation changes) while the paper is being grabbed.

---

## Properties

| Property         | Type         | Default           | Description                                                            |
|------------------|-------------|-------------------|------------------------------------------------------------------------|
| **grid_size**    | `Vector2i`  | `Vector2i(9, 9)`  | The number of columns (x) and rows (z) in the grid.                    |
| **spacing**      | `float`     | `0.021`           | The space between grid elements along the x and z axes.               |
| **object_scene** | `PackedScene` | *(none)*         | The scene (e.g., a small pyramid) to be instantiated in each grid cell.|
| **offset**       | `float`     | `0.085`           | A positional offset applied to each cell’s position.                   |

---

## Node References

- **label3D**: A `Label3D` node used to display debug information or status messages about the current decay action.
- **grab_paper**: A node that can be grabbed by the user. When grabbed, the script sets `decay_on = true` to start the random decay process.

---

## Internal State

- **decay_on**: A `bool` that tracks whether random decay is active. It’s set to `true` when the paper is grabbed, and `false` when dropped.
- **grid_elements**: An `Array[Node3D]` storing references to each instantiated object in the grid. Used for selecting a random element to decay.

---

## Methods

### _ready()
Called once when the node enters the scene tree. Invokes `create_grid()` to instantiate the grid of objects.

### _process(delta: float)
Runs every frame. If `decay_on` is `true`, calls `_decay()` to randomly decay one grid element per frame.

### create_grid()
Generates the 2D grid by looping through `grid_size.x` and `grid_size.y`. For each grid cell, calls `_instantiate_grid_element()` and adds the resulting object to `grid_elements`.

### _instantiate_grid_element(x: int, z: int) -> Node3D
Creates a new instance of `object_scene`, positions it according to `(x * spacing - offset, 0, z * spacing - offset)`, and adds it as a child of `grab_paper`.

### _decay()
Randomly selects an element from `grid_elements` and applies `_apply_random_change()`. Displays the changed element’s index in `label3D`.

### _apply_random_change(element: Node3D)
Applies a small random rotation and position offset to the given `element`. Internally calls `[_random_rotation_step()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random_rotation_step)` and `[_random_position_step()](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random_position_step)`.

### _random_rotation_step() -> Vector3
Generates a random Vector3 for rotation, in this case only affecting the Z-axis by `randf_range(-1, 1)`.

### _random_position_step() -> Vector3
Generates a small random Vector3 for position offsets, in this case only affecting X and Y by `randf_range(-0.001, 0.001)`.

### _on_grab_paper_grabbed(pickable: Variant, by: Variant)
Signal callback invoked when the player grabs the `grab_paper`. Sets `decay_on = true`, enabling decay each frame in `_process()`.

### _on_grab_paper_dropped(pickable: Variant)
Signal callback invoked when the player drops the `grab_paper`. Sets `decay_on = false`, disabling decay.

---

## [How It Works](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#how-it-works)
1. **Initialization**  
   - On `_ready()`, `create_grid()` instantiates a grid of objects. Each object is placed on the `grab_paper` node, offset in a grid pattern.

2. **Decay Activation**  
   - When the user grabs the paper (`_on_grab_paper_grabbed`), `decay_on` becomes `true`. Each frame, `_process(delta)` sees that `decay_on` is `true` and calls `_decay()`.

3. **Random Decay**  
   - `_decay()` picks a random element from `grid_elements`. It calls `_apply_random_change()`, which applies a small rotation and positional “jitter.” This continues until the user drops the paper.

4. **Stopping Decay**  
   - Dropping the paper (`_on_grab_paper_dropped`) sets `decay_on = false`, so `_process(delta)` no longer calls `_decay()`, and the objects remain in their current state.

---

## [Usage Notes](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#usage-notes)
- **Customizing Decay**  
  - Adjust the ranges in `_random_rotation_step()` and `_random_position_step()` for different decay intensities.
- **Grid Size & Spacing**  
  - Increase or decrease `grid_size` to create a larger or smaller array of objects.  
  - Modify `spacing` to control how tightly objects are packed.
- **Offset**  
  - If you prefer the grid centered around `(0,0,0)`, adjust or remove `offset`.
- **Objects**  
  - Replace `object_scene` with any 3D scene you want to spawn in a grid (e.g., cubes, custom meshes, etc.).

---

This Markdown file can be placed directly into a GitHub Wiki or a README to document how the **RandomDecayObjects** script works in your project.