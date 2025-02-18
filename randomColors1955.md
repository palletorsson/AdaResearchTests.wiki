
# Node3D Extension: Random Number Color Grid

This script extends the `Node3D` class in Godot Engine to create a grid of random numbers with associated color blocks. The grid is dynamically generated based on specified parameters and can be used for various visual applications.

## Properties

- **`font_file: FontFile`**: The font file to be used for rendering the numbers.
- **`grid_width: int`**: The number of columns in the grid (default: 10).
- **`grid_height: int`**: The number of rows per page (default: 28).
- **`number_spacing_x: float`**: The horizontal spacing between numbers (default: 0.3).
- **`number_spacing_y: float`**: The vertical spacing between numbers (default: 0.15).
- **`cluster_spacing_x: float`**: The horizontal spacing between clusters (default: 0.7).
- **`cluster_spacing_y: float`**: The vertical spacing between clusters (default: 0.6).
- **`change_interval: float`**: The interval at which the grid changes (default: 10.0 seconds).

## Methods

### `_ready()`

This method is called when the node is added to the scene. It initializes the grid by generating a random 3-digit number and scaling it to determine the starting index. It then calls `_create_label_grid()` to generate the grid.

### `_create_label_grid()`

This method creates the grid of labels and color blocks. It iterates through each row and column to generate random colors and their corresponding hex codes. The grid is spaced according to the specified parameters, and extra spacing is added after every 5 rows to simulate a page break.

## Variables

- **`label3D: Label3D`**: Reference to the main `Label3D` node.
- **`label3D_side_number: Label3D`**: Reference to the `Label3D` node displaying the side number.
- **`color_labels: Array[Label3D]`**: Array to store the generated labels.
- **`color_blocks: Array[MeshInstance3D]`**: Array to store the generated color blocks.
- **`timer: Timer`**: Timer to control the change interval.
- **`start_index: int`**: Randomized starting index for the grid.
- **`side_number: int`**: The 3-digit number displayed on the side.

## Helper Functions

- **`ColorHelper.color_to_hex(color: Color)`**: Converts a `Color` to a hex format string.
- **`ColorHelper.create_color_block(position: Vector3, color: Color)`**: Creates a visual representation of a color block at the specified position.
- **`LabelHelper.create_number_label(position: Vector3, text: String, font: FontFile)`**: Creates a `Label3D` with the specified text and font at the given position.

## Usage

1. Attach this script to a `Node3D` in your Godot scene.
2. Assign a `FontFile` to the `font_file` property.
3. Adjust the grid properties (`grid_width`, `grid_height`, spacing, etc.) as needed.
4. Run the scene to see the dynamically generated grid of random numbers and color blocks.

## Example

```gdscript
extends Node3D

extends Node3D

@export var font_file: FontFile
@export var grid_width: int = 10 # Number of columns (excluding the index column)
@export var grid_height: int = 28 # Number of rows per page
@export var number_spacing_x: float = 0.3
@export var number_spacing_y: float = 0.15  # Adjusted for better spacing
@export var cluster_spacing_x: float = 0.7
@export var cluster_spacing_y: float = 0.6
@export var change_interval: float = 10.0  

@onready var label3D = $Label3D
@onready var label3D_side_number = $Label3D_Side_Number

var color_labels: Array[Label3D] = []
var color_blocks: Array[MeshInstance3D] = []
var timer: Timer
var start_index: int = 100 + randi() % 900  # Randomized starting index
var side_number: int


func _ready():
	if font_file == null:
		push_error("Font file not assigned!")
		return

	# Generate a random 3-digit number (between 100 - 999)
	side_number = randi_range(100, 999)
	label3D_side_number.text = str(side_number)

	# Scale the start_index based on the original relation (17600 → 353)
	var scale_factor = 17600.0 / 353.0
	start_index = int(side_number * scale_factor)

	_create_label_grid()

func _create_label_grid():
	var current_y_offset = 0.0  # Keeps track of the Y position

	for row in range(grid_height): 
		var row_text = str(start_index + row) + "       "  # Start with the row index + tab

		for col in range(grid_width):
			# Generate a random color
			var color = Color(randf(), randf(), randf())
			var hex_code = ColorHelper.color_to_hex(color)  # Convert to hex format

			# Create color block visual representation
			var block_position = Vector3((col * number_spacing_x) - 1.7, -current_y_offset, 0.0)
			var color_block = ColorHelper.create_color_block(block_position, color)
			add_child(color_block)
			color_blocks.append(color_block)

		# Create a separate label for each row
		var row_label = LabelHelper.create_number_label(Vector3(-2, -current_y_offset, 0), row_text, font_file)
		row_label.font_size = 16
		row_label.outline_size = 3
		row_label.modulate = Color(0, 0, 0)  # Black text
		add_child(row_label)

		# Move down for the next row
		current_y_offset += number_spacing_y

		# Add extra spacing after every 5 rows to simulate a page break
		if (row + 1) % 5 == 0:
			current_y_offset += number_spacing_y * 1.2  # Larger spacing after every 5 rows


# ... (rest of the script)
```

This script is useful for creating visually appealing grids with random colors and numbers, which can be used in games, simulations, or other interactive applications.

---

This documentation provides a comprehensive overview of the script, its properties, methods, and usage, making it easier for other developers to understand and utilize the code.