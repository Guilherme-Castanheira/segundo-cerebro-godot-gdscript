# Godot Getting Started — Your first 2D game ("Dodge the Creeps!")

> Includes: `index_4.rst`, `01.project_setup.rst`, `02.player_scene.rst`, `03.coding_the_player.rst`, `04.creating_the_enemy.rst`, `05.the_main_game_scene.rst`, `06.heads_up_display.rst`, `07.finishing-up.rst`

---

## 1. Overview (`index_4.rst`)

In this step-by-step tutorial series, you create a complete 2D game called **"Dodge the Creeps!"** where the player moves and avoids randomly spawning enemies for as long as possible.

Lessons covered:
1. `01.project_setup`
2. `02.player_scene`
3. `03.coding_the_player`
4. `04.creating_the_enemy`
5. `05.the_main_game_scene`
6. `06.heads_up_display`
7. `07.finishing-up`

---

## 2. Setting up the project (`01.project_setup.rst`)

1. Create a new Godot project.
2. Extract `dodge_the_creeps_2d_assets.zip` and move the `art/` and `fonts/` folders into the project root (`res://`).
3. Configure portrait window in **Project > Project Settings > Display > Window**:
   - **Viewport Width:** `480`
   - **Viewport Height:** `720`
   - **Stretch > Mode:** `canvas_items`
   - **Stretch > Aspect:** `keep`
4. The project uses 3 independent scenes (`Player`, `Mob`, `HUD`) combined inside a `Main` scene.

---

## 3. Creating the player scene (`02.player_scene.rst`)

### Node Structure
- `Player` (`Area2D`) — group children so they aren't moved accidentally.
  - `AnimatedSprite2D`
  - `CollisionShape2D`

### Setup
- In `AnimatedSprite2D`, create two animations in `SpriteFrames`:
  - `walk`: `playerGrey_walk1`, `playerGrey_walk2`
  - `up`: `playerGrey_up1`, `playerGrey_up2`
- Set `AnimatedSprite2D` `Scale` to `(0.5, 0.5)`.
- Assign a `CapsuleShape2D` to `CollisionShape2D` and resize it to fit the sprite.
- Save as `player.tscn`.

---

## 4. Coding the player (`03.coding_the_player.rst`)

### Input Map Setup
In **Project > Project Settings > Input Map**, add four actions:
- `move_right` → Right Arrow
- `move_left` → Left Arrow
- `move_up` → Up Arrow
- `move_down` → Down Arrow

### Signals
- Define custom signal `hit`.
- Connect `Player`'s built-in `body_entered(body: Node2D)` signal to `_on_body_entered(_body)`.
- Use `set_deferred("disabled", true)` on `CollisionShape2D` so physics properties aren't modified mid-callback.

### Complete `player.gd`
```gdscript
extends Area2D

signal hit

@export var speed = 400 # How fast the player will move (pixels/sec).
var screen_size # Size of the game window.


func _ready():
	screen_size = get_viewport_rect().size
	hide()


func _process(delta):
	var velocity = Vector2.ZERO # The player's movement vector.
	if Input.is_action_pressed("move_right"):
		velocity.x += 1
	if Input.is_action_pressed("move_left"):
		velocity.x -= 1
	if Input.is_action_pressed("move_down"):
		velocity.y += 1
	if Input.is_action_pressed("move_up"):
		velocity.y -= 1

	if velocity.length() > 0:
		velocity = velocity.normalized() * speed
		$AnimatedSprite2D.play()
	else:
		$AnimatedSprite2D.stop()

	position += velocity * delta
	position = position.clamp(Vector2.ZERO, screen_size)

	if velocity.x != 0:
		$AnimatedSprite2D.animation = "walk"
		$AnimatedSprite2D.flip_v = false
		$AnimatedSprite2D.flip_h = velocity.x < 0
	elif velocity.y != 0:
		$AnimatedSprite2D.animation = "up"
		$AnimatedSprite2D.flip_v = velocity.y > 0


func _on_body_entered(_body):
	hide() # Player disappears after being hit.
	hit.emit()
	# Must be deferred as we can't change physics properties on a physics callback.
	$CollisionShape2D.set_deferred("disabled", true)


func start(pos):
	position = pos
	show()
	$CollisionShape2D.disabled = false
```

---

## 5. Creating the enemy (`04.creating_the_enemy.rst`)

### Node Structure
- `Mob` (`RigidBody2D`)
  - `AnimatedSprite2D`
  - `CollisionShape2D`
  - `VisibleOnScreenNotifier2D`

### Setup
- On `Mob`: set `Gravity Scale` to `0`, and uncheck layer `1` in **Collision > Mask** so mobs don't collide with each other.
- On `AnimatedSprite2D`: add animations `fly`, `swim`, and `walk` (each with **Animation Speed** `3`) and set `Scale` to `(0.75, 0.75)`.
- On `CollisionShape2D`: assign a `CapsuleShape2D` rotated `90` degrees.
- Connect `VisibleOnScreenNotifier2D`'s `screen_exited()` signal to `Mob`.
- Add `Mob` to a scene group named **`mobs`** (used later to clear old enemies on restart).

### Complete `mob.gd`
```gdscript
extends RigidBody2D


func _ready():
	var mob_types = Array($AnimatedSprite2D.sprite_frames.get_animation_names())
	$AnimatedSprite2D.animation = mob_types.pick_random()
	$AnimatedSprite2D.play()


func _on_visible_on_screen_notifier_2d_screen_exited():
	queue_free()
```

---

## 6. The main game scene (`05.the_main_game_scene.rst`)

### Node Structure
- `Main` (`Node`)
  - `ColorRect` (first child, added in Finishing Up for background)
  - `Player` (instantiated `player.tscn`)
  - `MobTimer` (`Timer`, `Wait Time`: `0.5`)
  - `ScoreTimer` (`Timer`, `Wait Time`: `1`)
  - `StartTimer` (`Timer`, `Wait Time`: `2`, `One Shot`: On)
  - `StartPosition` (`Marker2D`, `Position`: `(240, 450)`)
  - `MobPath` (`Path2D`, drawn clockwise around the screen edges and closed)
    - `MobSpawnLocation` (`PathFollow2D`)
  - `HUD` (instantiated `hud.tscn`, added in next lesson)
  - `Music` (`AudioStreamPlayer`, added in Finishing Up)
  - `DeathSound` (`AudioStreamPlayer`, added in Finishing Up)

### Key Concepts
- Assign `mob.tscn` to `@export var mob_scene: PackedScene` in the Inspector.
- Connect `Player.hit` → `game_over()`.
- Connect `timeout()` signals from `MobTimer`, `ScoreTimer`, and `StartTimer`.
- Use `PI` (radians) for angles and `add_child(mob)` to spawn instances.
- Set `main.tscn` as the **Main Scene**.

### Complete `main.gd` (including HUD & Audio integration)
```gdscript
extends Node

@export var mob_scene: PackedScene
var score


func game_over():
	$ScoreTimer.stop()
	$MobTimer.stop()
	$HUD.show_game_over()
	$Music.stop()
	$DeathSound.play()


func new_game():
	score = 0
	get_tree().call_group("mobs", "queue_free")
	$Player.start($StartPosition.position)
	$StartTimer.start()
	$HUD.update_score(score)
	$HUD.show_message("Get Ready")
	$Music.play()


func _on_score_timer_timeout():
	score += 1
	$HUD.update_score(score)


func _on_start_timer_timeout():
	$MobTimer.start()
	$ScoreTimer.start()


func _on_mob_timer_timeout():
	# Create a new instance of the Mob scene.
	var mob = mob_scene.instantiate()

	# Choose a random location on Path2D.
	var mob_spawn_location = $MobPath/MobSpawnLocation
	mob_spawn_location.progress_ratio = randf()

	# Set the mob's position to the random location.
	mob.position = mob_spawn_location.position

	# Set the mob's direction perpendicular to the path direction.
	var direction = mob_spawn_location.rotation + PI / 2

	# Add some randomness to the direction.
	direction += randf_range(-PI / 4, PI / 4)
	mob.rotation = direction

	# Choose the velocity for the mob.
	var velocity = Vector2(randf_range(150.0, 250.0), 0.0)
	mob.linear_velocity = velocity.rotated(direction)

	# Spawn the mob by adding it to the Main scene.
	add_child(mob)
```

---

## 7. Heads up display (`06.heads_up_display.rst`)

### Node Structure
- `HUD` (`CanvasLayer`) — draws UI on a layer above the game world.
  - `ScoreLabel` (`Label`) — text `"0"`, centered, Anchor Preset: `Center Top`.
  - `Message` (`Label`) — text `"Dodge the Creeps!"`, centered, Autowrap Mode: `Word`, Size X: `480`, Anchor Preset: `Center`.
  - `StartButton` (`Button`) — text `"Start"`, Size: `(200, 100)`, Anchor Preset: `Center Bottom`, Position Y: `580`.
  - `MessageTimer` (`Timer`) — `Wait Time`: `2`, `One Shot`: On.

Set font `Xolonium-Regular.ttf` at size `64` under **Theme Overrides** on `ScoreLabel`, `Message`, and `StartButton`.

### Complete `hud.gd`
```gdscript
extends CanvasLayer

# Notifies `Main` node that the button has been pressed
signal start_game


func show_message(text):
	$Message.text = text
	$Message.show()
	$MessageTimer.start()


func show_game_over():
	show_message("Game Over")
	# Wait until the MessageTimer has counted down.
	await $MessageTimer.timeout

	$Message.text = "Dodge the Creeps!"
	$Message.show()
	# Make a one-shot timer and wait for it to finish.
	await get_tree().create_timer(1.0).timeout
	$StartButton.show()


func update_score(score):
	$ScoreLabel.text = str(score)


func _on_start_button_pressed():
	$StartButton.hide()
	start_game.emit()


func _on_message_timer_timeout():
	$Message.hide()
```

---

## 8. Finishing up (`07.finishing-up.rst`)

- **Background:** Add a `ColorRect` as the first child of `Main`, choose a color, and set **Layout > Anchors Preset > Full Rect**. (Or use `TextureRect` for an image.)
- **Sound effects:** Add two `AudioStreamPlayer` children to `Main`:
  - `Music` → `House In a Forest Loop.ogg` (click arrow → **Make Unique** → enable `Loop`).
  - `DeathSound` → `gameover.wav`.
- **Keyboard shortcut:** Add an `start_game` action mapped to `Enter` in **Input Map**. On `StartButton`, create a `Shortcut` resource → add an `InputEventAction` element set to `start_game`.
- **Sharing:** Export for target OS and compress the exported executable and `.pck` file into a `.zip`.