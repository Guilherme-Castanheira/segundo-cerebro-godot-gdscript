# Godot Getting Started — Step by step

> Includes: `index_2.rst`, `nodes_and_scenes.rst`, `instancing.rst`, `scripting_languages.rst`, `scripting_first_script.rst`, `scripting_player_input.rst`, `signals.rst`

---

## 1. Overview (`index_2.rst`)

This series builds upon the Introduction to Godot and gets you started with the editor and the engine. You will learn about nodes and scenes, code your first classes with GDScript, use signals to make nodes communicate with one another, and more.

Lessons covered:
1. `nodes_and_scenes`
2. `instancing`
3. `scripting_languages`
4. `scripting_first_script`
5. `scripting_player_input`
6. `signals`

---

## 2. Nodes and Scenes (`nodes_and_scenes.rst`)

A Godot game is a tree of scenes, and each scene is a tree of nodes.

### Nodes
**Nodes are the fundamental building blocks of your game.** All nodes have:
- A name.
- Editable properties.
- Callbacks to update every frame.
- Ability to be extended with new properties and functions.
- Ability to be added to another node as a child (forming a tree).

### Scenes
When you organize nodes in a tree (e.g., `CharacterBody2D`, `Sprite2D`, `Camera2D`, `CollisionShape2D`), you create a **scene**. Once saved, scenes work like custom node types that can be added as children of other nodes.
- They always have one **root node**.
- They can be saved to disk (`.tscn`) and loaded later.
- You can create as many instances of a scene as you'd like.
- Your project requires one **main scene** (first scene loaded when running the game).

### Creating Your First Scene
- Presets for a root node in an empty scene: **2D Scene** (`Node2D`), **3D Scene** (`Node3D`), **User Interface** (`Control`), or **Other Node**.
- Adding a `Label` node switches to the 2D workspace.
- Change the `Text` property in the **Inspector** dock to `"Hello World"`.
- Save the scene inside `res://` (project root resource path), e.g., `label.tscn`.
- **Run Current Scene:** `F6` (`Cmd + R` on macOS).
- **Quit Running Scene:** `F8` (`Cmd + .` on macOS).
- **Run Project (Main Scene):** `F5` (`Cmd + B` on macOS) — saved in `project.godot`.

---

## 3. Creating instances (`instancing.rst`)

Scenes saved as `.tscn` ("text scene" / Packed Scenes) act as blueprints. Replicating an object from a template scene is called **instantiation**.

### Working with Instances in the Editor
- Click the **link icon** at the top of the Scene dock to instantiate a scene as a child of the selected node.
- Duplicate instances with `Ctrl + D` (`Cmd + D` on macOS).
- Modifying the original scene (`ball.tscn`) updates all instances.
- Modifying a property on a specific instance overrides the template value (indicated by a gray **revert** icon).
- **Note on Resources:** Properties like `PhysicsMaterial` are *resources* shared across instances; right-click and choose **Make Unique** to edit them for a single instance.

### Scene Instances as a Design Language
Instead of abstract architectural patterns like MVC, structure your project around the elements players see in the game. Create a scene for each element (e.g., Room → House → Citadel → World) and compose them via instantiation.

Benefits:
- Divide your game into reusable components.
- Structure and encapsulate complex systems.
- Think about your game project's structure in a natural way.

---

## 4. Scripting languages (`scripting_languages.rst`)

**Scripts attach to a node and extend its behavior**, inheriting all functions and properties of that node.

### Official Scripting Languages
Godot officially supports the following languages (which can be mixed in the same project):
1. **GDScript** — Recommended for beginners. Built specifically for Godot with simple indentation-based syntax, fast loading, tight editor integration, built-in vector/transform types, no tracing garbage collector (uses reference counting), and gradual typing.
2. **C and C++ (via GDExtension)** — Best performance without recompiling Godot. Can be used selectively for demanding algorithms.

---

## 5. Creating your first script (`scripting_first_script.rst`)

In this hands-on lesson, you create a `Sprite2D` node using `icon.svg`, attach a script (`sprite_2d.gd`) with the `Object: Empty` template, and make the icon move in circles.

### Key Concepts
- Every GDScript file is implicitly a class. `extends Sprite2D` inherits all properties and functions of `Sprite2D` (and its parents `Node2D`, `CanvasItem`, `Node`). Omitting `extends` defaults to `RefCounted`.
- Inspector shows properties in **Title Case**; GDScript uses **snake_case**.
- `_init()` is the constructor, called when the object is created in memory.
- `_process(delta)` is a virtual function called every frame; `delta` is the time elapsed since the last frame, keeping movement framerate-independent.
- Angles in Godot use **radians** by default (`PI` = 180°).
- Use `Ctrl + Click` (`Cmd + Click` on macOS) on built-in properties/functions to open their documentation.

### Complete `sprite_2d.gd` (Rotating in Circles)
```gdscript
extends Sprite2D

var speed = 400
var angular_speed = PI


func _process(delta):
	rotation += angular_speed * delta

	var velocity = Vector2.UP.rotated(rotation) * speed

	position += velocity * delta
```

---

## 6. Listening to player input (`scripting_player_input.rst`)

Godot provides two main tools to handle player input:
1. **Input callbacks** (mainly `_unhandled_input()`) — best for discrete events that don't happen every frame (e.g., pressing `Space` to jump).
2. **`Input` singleton** — globally accessible object, best for checking input every frame inside `_process()`.

`Input.is_action_pressed("action_name")` returns `true` while an action is held down. Built-in actions like `"ui_left"`, `"ui_right"`, and `"ui_up"` can be viewed and edited in **Project > Project Settings > Input Map**.

### Complete `sprite_2d.gd` (With Player Input)
```gdscript
extends Sprite2D

var speed = 400
var angular_speed = PI


func _process(delta):
	var direction = 0
	if Input.is_action_pressed("ui_left"):
		direction = -1
	if Input.is_action_pressed("ui_right"):
		direction = 1

	rotation += angular_speed * direction * delta

	var velocity = Vector2.ZERO
	if Input.is_action_pressed("ui_up"):
		velocity = Vector2.UP.rotated(rotation) * speed

	position += velocity * delta
```

---

## 7. Using signals (`signals.rst`)

**Signals** are messages that nodes emit when something specific happens to them (e.g., a button being pressed). Other nodes can connect to a signal and call a function when the event occurs. This implements the Observer pattern, limiting coupling between objects.

Since Godot 4.0, signals are first-class types (`Signal`) that can be passed directly as arguments.

### Naming Conventions
- **GDScript:** Classes/nodes in `PascalCase`, variables/functions in `snake_case`, constants in `ALL_CAPS`. Callback methods follow `_on_node_name_signal_name`.

### Connecting a Signal in the Editor
1. Select the emitting node (e.g., `Button`).
2. Open the **Signals** dock next to the **Inspector**.
3. Double-click the signal (e.g., `pressed`).
4. Select the receiving node (e.g., `Sprite2D`) and click **Connect**. Godot generates the callback method (e.g., `_on_button_pressed()`).

### Connecting a Signal via Code
Necessary when creating nodes or instantiating scenes at runtime:
```gdscript
func _ready():
	var timer = get_node("Timer")
	timer.timeout.connect(_on_timer_timeout)
```

### Complete `sprite_2d.gd` (Button + Timer Signals)
```gdscript
extends Sprite2D

var speed = 400
var angular_speed = PI


func _ready():
	var timer = get_node("Timer")
	timer.timeout.connect(_on_timer_timeout)


func _process(delta):
	rotation += angular_speed * delta
	var velocity = Vector2.UP.rotated(rotation) * speed
	position += velocity * delta


func _on_button_pressed():
	set_process(not is_processing())


func _on_timer_timeout():
	visible = not visible
```

### Custom Signals
Define custom signals with the `signal` keyword (use past tense names) and emit them with `.emit()`:
```gdscript
extends Node2D

signal health_depleted
signal health_changed(old_value, new_value)

var health = 10

func take_damage(amount):
	var old_health = health
	health -= amount
	health_changed.emit(old_health, health)
	if health <= 0:
		health_depleted.emit()
```