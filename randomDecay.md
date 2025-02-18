<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is an example of <strong>GitHub Markdown</strong> documentation for your <strong>RandomDecayObjects</strong> script. You can place this in your project’s Wiki or in a <code inline="">README.md</code> file.</p>
<hr>
<h1>Random Decay Objects</h1>
<p>This script spawns a grid of objects (e.g., small pyramids) on a “paper” object. While the paper is <strong>grabbed</strong> by the player, a random object in the grid <strong>decays</strong> each frame by applying a small random rotation and position offset. When the paper is dropped, the decay stops.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#script-overview">Script Overview</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#exported-variables">Exported Variables</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#node-references">Node References</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#internal-variables">Internal Variables</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#lifecycle-methods">Lifecycle Methods</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#grid-creation">Grid Creation</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random-decay-helpers">Random Decay Helpers</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#grab-event-handlers">Grab Event Handlers</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#example-usage">Example Usage</a></li>
<li><a href="https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#potential-improvements">Potential Improvements</a></li>
</ol>
<hr>
<h2>Script Overview</h2>
<ul>
<li><strong>File:</strong> <code inline="">RandomDecayObjects.gd</code></li>
<li><strong>Type:</strong> Inherits from <code inline="">Node3D</code></li>
<li><strong>Purpose:</strong>
<ol>
<li>Create a grid of objects (instantiated from a <code inline="">PackedScene</code>).</li>
<li>Apply small random rotations/position shifts (decay) to one object per frame while the paper is grabbed.</li>
</ol>
</li>
</ul>
<p>When <code inline="">grab_paper</code> is grabbed, <code inline="">decay_on</code> is set to <code inline="">true</code>, triggering decay. When it’s dropped, <code inline="">decay_on</code> is set to <code inline="">false</code>, halting the effect.</p>
<hr>
<h2>Exported Variables</h2>

Variable | Type | Default | Description
-- | -- | -- | --
grid_size | Vector2i | (9, 9) | Dimensions of the grid along the X and Z axes.
spacing | float | 0.021 | Distance between each object in the grid.
object_scene | PackedScene | None | Scene to instantiate at each grid cell (e.g. a prism).
offset | float | 0.085 | Additional offset subtracted from the grid positions to shift the entire layout.


<hr>
<h2>Lifecycle Methods</h2>
<h3><code inline="">func _ready()</code></h3>
<p>Called when the node enters the scene tree.</p>
<pre><code class="language-gdscript">func _ready():
    create_grid()
</code></pre>
<ul>
<li><strong>What It Does</strong>: Invokes <code inline="">create_grid()</code> to instantiate and position the grid objects.</li>
</ul>
<h3><code inline="">func _process(delta: float)</code></h3>
<p>Called every frame. If <code inline="">decay_on</code> is true, calls <code inline="">_decay()</code>.</p>
<pre><code class="language-gdscript">func _process(delta: float) -&gt; void:
    if decay_on:
        _decay()
</code></pre>
<ul>
<li><strong>What It Does</strong>: Triggers random decay while the paper is being held.</li>
</ul>
<hr>
<h2>Grid Creation</h2>
<h3><code inline="">func create_grid()</code></h3>
<p>Creates a 2D grid of objects with dimensions <code inline="">(grid_size.x, grid_size.y)</code>.</p>
<pre><code class="language-gdscript">func create_grid() -&gt; void:
    for x in range(grid_size.x):
        for z in range(grid_size.y):
            var element = _instantiate_grid_element(x, z)
            grid_elements.append(element)
</code></pre>
<h3><code inline="">func _instantiate_grid_element(x, z) -&gt; Node3D</code></h3>
<p>Instantiates a single object at a position calculated from <code inline="">spacing</code> and <code inline="">offset</code>.</p>
<pre><code class="language-gdscript">func _instantiate_grid_element(x: int, z: int) -&gt; Node3D:
    var instance = object_scene.instantiate()
    instance.position = Vector3(x * spacing - offset, 0, z * spacing - offset)
    instance.rotation_degrees = Vector3.ZERO
    grab_paper.add_child(instance)
    return instance
</code></pre>
<ul>
<li><strong>Parent</strong>: Each object is added as a child of <code inline="">grab_paper</code>.</li>
<li><strong>Position</strong>: The <code inline="">offset</code> is subtracted to shift the entire grid.</li>
<li><strong>Rotation</strong>: Initially set to zero.</li>
</ul>
<hr>
<h2>Random Decay Helpers</h2>
<h3><code inline="">func _apply_random_change(element: Node3D) -&gt; void</code></h3>
<p>Applies a random rotation and position shift to the given element.</p>
<pre><code class="language-gdscript">func _apply_random_change(element: Node3D) -&gt; void:
    element.rotation_degrees += _random_rotation_step()
    element.position += _random_position_step()
</code></pre>
<h3><code inline="">func _random_rotation_step() -&gt; Vector3</code></h3>
<p>Generates a small random rotation around the Z-axis.</p>
<pre><code class="language-gdscript">func _random_rotation_step() -&gt; Vector3:
    return Vector3(0, 0, randf_range(-1, 1))
</code></pre>
<h3><code inline="">func _random_position_step() -&gt; Vector3</code></h3>
<p>Generates a small random offset in the X and Y directions.</p>
<pre><code class="language-gdscript">func _random_position_step() -&gt; Vector3:
    return Vector3(randf_range(-0.001, 0.001), randf_range(-0.001, 0.001), 0)
</code></pre>
<hr>
<h2>Grab Event Handlers</h2>
<h3><code inline="">func _on_grab_paper_grabbed(pickable, by) -&gt; void</code></h3>
<p>Called when the paper is grabbed. Activates <code inline="">decay_on</code>.</p>
<pre><code class="language-gdscript">func _on_grab_paper_grabbed(pickable: Variant, by: Variant) -&gt; void:
    decay_on = true
</code></pre>
<h3><code inline="">func _on_grab_paper_dropped(pickable) -&gt; void</code></h3>
<p>Called when the paper is dropped. Deactivates <code inline="">decay_on</code>.</p>
<pre><code class="language-gdscript">func _on_grab_paper_dropped(pickable: Variant) -&gt; void:
    decay_on = false
</code></pre>
<hr>
<h2>Example Usage</h2>
<p><strong>Steps to test the random decay:</strong></p>
<ol>
<li>
<p><strong>Attach the Script</strong></p>
<ul>
<li>Attach <code inline="">RandomDecayObjects.gd</code> to a <code inline="">Node3D</code> in your scene (named, for instance, <code inline="">RandomDecayObjects</code>).</li>
</ul>
</li>
<li>
<p><strong>Set Properties</strong></p>
<ul>
<li>In the Inspector, configure:
<ul>
<li><code inline="">grid_size</code> (e.g., <code inline="">9, 9</code>)</li>
<li><code inline="">spacing</code> (e.g., <code inline="">0.021</code>)</li>
<li><code inline="">object_scene</code> (drag in your pyramid or any other 3D object)</li>
<li><code inline="">offset</code> (e.g., <code inline="">0.085</code>)</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Connect Grab Signals</strong></p>
<ul>
<li>Make sure your <code inline="">GrabPaper</code> node emits <code inline="">grabbed</code> and <code inline="">dropped</code> signals to <code inline="">_on_grab_paper_grabbed</code> and <code inline="">_on_grab_paper_dropped</code>.</li>
</ul>
</li>
<li>
<p><strong>Run the Scene</strong></p>
<ul>
<li>When you grab the <code inline="">GrabPaper</code>, each frame calls <code inline="">_decay()</code>, randomly selecting one object in the grid and shifting it.</li>
</ul>
</li>
<li>
<p><strong>Release the Paper</strong></p>
<ul>
<li>Decay stops once the paper is no longer held.</li>
</ul>
</li>
</ol>
<hr>
<h2>Potential Improvements</h2>
<ul>
<li><strong>Adjust Decay Range</strong>: Expose additional variables to tweak rotation and position ranges.</li>
<li><strong>Batch Decay</strong>: Instead of decaying one element per frame, consider decaying multiple or using a timer for more controlled randomness.</li>
<li><strong>Reset / Regenerate</strong>: Add a function to clear and recreate the grid on demand.</li>
<li><strong>Visual Feedback</strong>: Change the material or color of decaying objects for better user feedback.</li>
<li><strong>Integrate Helpers</strong>: Move random rotation/position logic to a dedicated helper script for reusability across different scenes.</li>
</ul>
<hr>
<p><strong>License</strong>: <a href="https://opensource.org/licenses/MIT">MIT</a></p>
<p>For more details, check out our <a href="https://chatgpt.com/wiki">Wiki Home</a>. Feel free to open an <a href="https://chatgpt.com/issues">Issue</a> or a <a href="https://chatgpt.com/pulls">Pull Request</a> if you have improvements or bug fixes!</p>
<hr>
<p>This Markdown can be added to your repository’s <strong>Wiki</strong> or included in a <code inline="">README.md</code> file for easy reference. Adjust links (e.g., to your actual Wiki pages, Issues, or Pull Requests) as needed.</p></body></html><!--EndFragment-->
</body>
</html>Below is an example of **GitHub Markdown** documentation for your **RandomDecayObjects** script. You can place this in your project’s Wiki or in a `README.md` file.

---

# Random Decay Objects

This script spawns a grid of objects (e.g., small pyramids) on a “paper” object. While the paper is **grabbed** by the player, a random object in the grid **decays** each frame by applying a small random rotation and position offset. When the paper is dropped, the decay stops.

---

## Table of Contents
1. [[Script Overview](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#script-overview)](#script-overview)  
2. [[Exported Variables](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#exported-variables)](#exported-variables)  
3. [[Node References](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#node-references)](#node-references)  
4. [[Internal Variables](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#internal-variables)](#internal-variables)  
5. [[Lifecycle Methods](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#lifecycle-methods)](#lifecycle-methods)  
6. [[Grid Creation](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#grid-creation)](#grid-creation)  
7. [[Random Decay Helpers](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#random-decay-helpers)](#random-decay-helpers)  
8. [[Grab Event Handlers](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#grab-event-handlers)](#grab-event-handlers)  
9. [[Example Usage](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#example-usage)](#example-usage)  
10. [[Potential Improvements](https://chatgpt.com/c/67b478b2-593c-8009-96a3-a3b067c7a2f4?model=o3-mini-high#potential-improvements)](#potential-improvements)

---

## Script Overview

- **File:** `RandomDecayObjects.gd`  
- **Type:** Inherits from `Node3D`  
- **Purpose:**  
  1. Create a grid of objects (instantiated from a `PackedScene`).  
  2. Apply small random rotations/position shifts (decay) to one object per frame while the paper is grabbed.  

When `grab_paper` is grabbed, `decay_on` is set to `true`, triggering decay. When it’s dropped, `decay_on` is set to `false`, halting the effect.

---

## Exported Variables

| Variable         | Type        | Default          | Description                                                                              |
|------------------|------------|------------------|------------------------------------------------------------------------------------------|
| `grid_size`      | `Vector2i` | `(9, 9)`         | Dimensions of the grid along the X and Z axes.                                           |
| `spacing`        | `float`    | `0.021`          | Distance between each object in the grid.                                               |
| `object_scene`   | `PackedScene` | *None*        | Scene to instantiate at each grid cell (e.g. a prism).                                   |
| `offset`         | `float`    | `0.085`          | Additional offset subtracted from the grid positions to shift the entire layout.         |

---

## Node References

| Node           | Type     | Description                                                          |
|----------------|----------|----------------------------------------------------------------------|
| `label3D`      | `Label3D`| Displays debug or status text (e.g., which element changed).          |
| `grab_paper`   | `Node3D` | Parent node for instantiated objects; grabbing it activates decay.    |

---

## Internal Variables

| Variable         | Type             | Description                                                                                           |
|------------------|------------------|-------------------------------------------------------------------------------------------------------|
| `grid_elements`  | `Array[Node3D]` | Stores references to each object in the grid.                                                         |
| `decay_on`       | `bool`          | Toggles the random decay effect. **True** when the paper is grabbed, **false** when dropped.          |

---

## Lifecycle Methods

### `func _ready()`
Called when the node enters the scene tree.

```gdscript
func _ready():
    create_grid()
```

- **What It Does**: Invokes `create_grid()` to instantiate and position the grid objects.

### `func _process(delta: float)`
Called every frame. If `decay_on` is true, calls `_decay()`.

```gdscript
func _process(delta: float) -> void:
    if decay_on:
        _decay()
```

- **What It Does**: Triggers random decay while the paper is being held.

---

## Grid Creation

### `func create_grid()`
Creates a 2D grid of objects with dimensions `(grid_size.x, grid_size.y)`.

```gdscript
func create_grid() -> void:
    for x in range(grid_size.x):
        for z in range(grid_size.y):
            var element = _instantiate_grid_element(x, z)
            grid_elements.append(element)
```

### `func _instantiate_grid_element(x, z) -> Node3D`
Instantiates a single object at a position calculated from `spacing` and `offset`.

```gdscript
func _instantiate_grid_element(x: int, z: int) -> Node3D:
    var instance = object_scene.instantiate()
    instance.position = Vector3(x * spacing - offset, 0, z * spacing - offset)
    instance.rotation_degrees = Vector3.ZERO
    grab_paper.add_child(instance)
    return instance
```

- **Parent**: Each object is added as a child of `grab_paper`.  
- **Position**: The `offset` is subtracted to shift the entire grid.  
- **Rotation**: Initially set to zero.

---

## Random Decay Helpers

### `func _apply_random_change(element: Node3D) -> void`
Applies a random rotation and position shift to the given element.

```gdscript
func _apply_random_change(element: Node3D) -> void:
    element.rotation_degrees += _random_rotation_step()
    element.position += _random_position_step()
```

### `func _random_rotation_step() -> Vector3`
Generates a small random rotation around the Z-axis.

```gdscript
func _random_rotation_step() -> Vector3:
    return Vector3(0, 0, randf_range(-1, 1))
```

### `func _random_position_step() -> Vector3`
Generates a small random offset in the X and Y directions.

```gdscript
func _random_position_step() -> Vector3:
    return Vector3(randf_range(-0.001, 0.001), randf_range(-0.001, 0.001), 0)
```

---

## Grab Event Handlers

### `func _on_grab_paper_grabbed(pickable, by) -> void`
Called when the paper is grabbed. Activates `decay_on`.

```gdscript
func _on_grab_paper_grabbed(pickable: Variant, by: Variant) -> void:
    decay_on = true
```

### `func _on_grab_paper_dropped(pickable) -> void`
Called when the paper is dropped. Deactivates `decay_on`.

```gdscript
func _on_grab_paper_dropped(pickable: Variant) -> void:
    decay_on = false
```

---

## Example Usage

**Steps to test the random decay:**

1. **Attach the Script**  
   - Attach `RandomDecayObjects.gd` to a `Node3D` in your scene (named, for instance, `RandomDecayObjects`).
   
2. **Set Properties**  
   - In the Inspector, configure:
     - `grid_size` (e.g., `9, 9`)
     - `spacing` (e.g., `0.021`)
     - `object_scene` (drag in your pyramid or any other 3D object)
     - `offset` (e.g., `0.085`)

3. **Connect Grab Signals**  
   - Make sure your `GrabPaper` node emits `grabbed` and `dropped` signals to `_on_grab_paper_grabbed` and `_on_grab_paper_dropped`.

4. **Run the Scene**  
   - When you grab the `GrabPaper`, each frame calls `_decay()`, randomly selecting one object in the grid and shifting it.

5. **Release the Paper**  
   - Decay stops once the paper is no longer held.

---

## Potential Improvements

- **Adjust Decay Range**: Expose additional variables to tweak rotation and position ranges.  
- **Batch Decay**: Instead of decaying one element per frame, consider decaying multiple or using a timer for more controlled randomness.  
- **Reset / Regenerate**: Add a function to clear and recreate the grid on demand.  
- **Visual Feedback**: Change the material or color of decaying objects for better user feedback.  
- **Integrate Helpers**: Move random rotation/position logic to a dedicated helper script for reusability across different scenes.

---

**License**: [[MIT](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT)

For more details, check out our [[Wiki Home](https://chatgpt.com/wiki)](../wiki). Feel free to open an [[Issue](https://chatgpt.com/issues)](../issues) or a [[Pull Request](https://chatgpt.com/pulls)](../pulls) if you have improvements or bug fixes!

---

This Markdown can be added to your repository’s **Wiki** or included in a `README.md` file for easy reference. Adjust links (e.g., to your actual Wiki pages, Issues, or Pull Requests) as needed.