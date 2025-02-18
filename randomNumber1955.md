Here's a structured GitHub wiki documentation for your **random number book page** system.

---

# Random Number Book Page System

## Overview

This system dynamically generates pages of random numbers formatted similarly to historical random digit tables. Each page starts with an **index number**, followed by a **table of five-digit numbers** arranged into **columns** with structured spacing. The system also assigns a **random page number** to each page based on scaling.

## Features

- 📖 **Dynamic Number Grid**: Generates structured 5-digit random numbers in a formatted table.
- 🔢 **Index Column**: Each row starts with an index number.
- 📄 **Header and Page Numbering**: The title and page number are dynamically assigned.
- 🎲 **Random Page Numbers**: Page numbers are generated in the range of **100-999**.
- 📏 **Proper Formatting**: Tabs and spacing are applied to keep the structure clear.
- 📜 **Multi-page System**: Can generate multiple pages with different number sets.

---

## Code Structure

### **Main Script: `randomNumberBookPage.gd`**

This script is attached to each random number book page instance.

```gdscript
extends Node3D 

@export var font_file: FontFile
@export var grid_width: int = 10  # Number of columns (excluding the index column)
@export var grid_height: int = 28 # Number of rows per page
@export var number_spacing_x: float = 0.3
@export var number_spacing_y: float = 0.15  # Increased for better spacing
@export var cluster_spacing_x: float = 0.7
@export var cluster_spacing_y: float = 0.6
@export var change_interval: float = 10.0  

@onready var label3D = $Label3D
@onready var label3D_side_number = $Label3D_Side_Number

var number_labels: Array[Label3D] = []
var timer: Timer
var side_number: int
var start_index: int  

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
        var row_number_text = str(start_index + row) + "       "  # Start with the row index + tab

        for col in range(grid_width):
            # Generate a new 5-digit number
            var number = NumberHelper.random_5_digit_number()
            row_number_text += number + "  "

            # Insert a tab after every second number cluster
            if (col + 1) % 2 == 0:
                row_number_text += "       "

        # Create a separate label for each row
        var row_label = LabelHelper.create_number_label(Vector3(0, -current_y_offset, 0), row_number_text, font_file)
        row_label.font_size = 16
        row_label.outline_size = 3
        row_label.modulate = Color(0, 0, 0)  # Black text
        add_child(row_label)

        # Move down for the next row
        current_y_offset += number_spacing_y

        # Add extra spacing after every 5 rows to simulate a page break
        if (row + 1) % 5 == 0:
            current_y_offset += number_spacing_y * 1.2  # Larger spacing after every 5 rows
```

---

## **Helper Functions**

### **`NumberHelper.gd`**
Handles number generation.

```gdscript
extends Node
class_name NumberHelper

# Generates a 5-digit random number
static func random_5_digit_number() -> String:
    return str(randi() % 100000).pad_zeros(5)
```

### **`LabelHelper.gd`**
Handles creating labels dynamically.

```gdscript
extends Node
class_name LabelHelper

static func create_number_label(position: Vector3, text: String, font: FontFile) -> Label3D:
    var label = Label3D.new()
    label.text = text
    label.font = font
    label.font_size = 16
    label.outline_size = 3
    label.modulate = Color(0, 0, 0)  # Black text
    label.position = position
    return label
```

---

## **Scene Structure**
```
📂 randomNumberBookPageCollection/
│── 📄 randomNumberBookPage1955.tscn
│── 📄 randomNumberBookPage1956.tscn
│── 📄 randomNumberBookPage1957.tscn
│── 📄 randomNumberBookPage1958.tscn
│── 📄 randomNumberBookPage1959.tscn
│── 📄 Camera3D.tscn
│── 📄 OmniLight3D.tscn
```

Each **randomNumberBookPage** represents an individual page.

---

## **Future Improvements**
- 🖌 **Colored Variations**: Implement a version with random color variations.
- 📖 **Interactive Page Flipping**: Allow players to flip between pages dynamically.
- 🔍 **Zoom Functionality**: Improve legibility in VR.
- 🎲 **Random Patterns**: Introduce structured randomness for better visualization.

---

This documentation should fit well in your GitHub **Wiki** section! Let me know if you want any modifications. 🚀