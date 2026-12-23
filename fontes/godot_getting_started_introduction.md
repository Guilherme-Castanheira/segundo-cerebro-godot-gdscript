# Godot Getting Started — Introduction

> Includes: `index_3.rst`, `introduction_to_godot.rst`, `learn_to_code_with_gdscript.rst`, `key_concepts_overview.rst`, `first_look_at_the_editor.rst`, `learning_new_features.rst`, `godot_design_philosophy.rst`

## 1. Overview (`index_3.rst`)

This series introduces you to Godot, gives an overview of its features, explains its core concepts, walks you through the editor interface, and shares tips for learning effectively.

Lessons covered:
1. `introduction_to_godot`
2. `learn_to_code_with_gdscript`
3. `key_concepts_overview`
4. `first_look_at_the_editor`
5. `learning_new_features`
6. `godot_design_philosophy`

## 2. Introduction to Godot (`introduction_to_godot.rst`)

### What is Godot?
Godot is a general-purpose 2D and 3D game engine for desktop, mobile, web, and console projects (consoles require strong programming skills or a porting partner).

Development began in-house in 2001, and Godot was released as open source in 2014. Examples include *Cassette Beasts*, *PVKK*, *Usagi Shima*, *Pixelorama*, and *RPG in a Box*.

### How Does It Work and Look?
Godot ships with an integrated game editor containing a code editor, animation editor, tilemap editor, shader editor, debugger, profiler, and more. It also supports external workflows (e.g., Blender 3D scene imports, VS Code and Emacs plugins for GDScript).

### Programming Languages
- **GDScript:** Godot-specific, tightly integrated, lightweight syntax.
- **GDExtension:** Write gameplay or high-performance algorithms in C++ or other languages without recompiling the engine.
- **Engine modules:** Directly extend the open-source engine.

### What Do You Need to Know?
Good programming foundations and familiarity with object-oriented programming (classes and objects) help you make the most of Godot. For complete beginners, GDQuest's free open-source *Learn GDScript From Zero* is recommended (desktop or browser).

## 3. Learn to code with GDScript (`learn_to_code_with_gdscript.rst`)

If you are new to programming, Godot recommends starting with **GDScript** because it is designed to be simple, fast, and easy to learn. The programming concepts you learn with GDScript transfer to other languages.

You can practice interactively in the browser with **Learn GDScript From Zero** (https://gdquest.github.io/learn-gdscript/?ref=godot-docs).

## 4. Overview of Godot's key concepts (`key_concepts_overview.rst`)

Godot revolves around four core abstractions:

1. **Nodes:** The smallest building blocks of your game, arranged into trees (e.g., `CharacterBody2D`, `Camera2D`, `Sprite2D`, `CollisionShape2D`). 2D nodes end in `2D`; 3D nodes end in `3D` (in Godot 4, `Spatial` became `Node3D`).
2. **Scenes:** A tree of one or more nodes saved as a reusable unit (a character, weapon, menu, house, or entire level). Scenes fill the role of both prefabs and scenes in other engines, and they can be nested inside one another.
3. **The Scene Tree:** All of your game's scenes come together into a single tree of scenes (and therefore nodes).
4. **Signals:** Nodes emit signals when events occur (Godot's implementation of the *observer* pattern), letting nodes communicate without hard-wiring code references (e.g., buttons emitting `pressed`, collisions, areas entered, or custom signals).

## 5. First look at Godot's interface (`first_look_at_the_editor.rst`)

### The Project Manager
The first window when launching Godot:
- **Projects tab:** Manage, import, or create projects.
- **Asset Library tab:** Switch network mode to **Online** to browse open-source demo projects and community assets.
- **Settings menu:** Change language, interface theme, display scale, network mode, and directory naming convention.

### Main Areas of the Editor
- **Top bar:** Main menu (left), workspace switching buttons (center), playtest buttons & Movie Maker Mode toggle (right).
- **Scene selector:** Open scenes as tabs, `+` button for a new scene, and distraction-free mode toggle (far right).
- **Viewport & Toolbar:** Central editing area with context-sensitive tools (move, scale, lock, etc.).
- **Docks (sides):**
  - **FileSystem dock:** Lists project files (scripts, images, audio, etc.).
  - **Scene dock:** Lists the active scene's node hierarchy.
  - **Inspector dock:** Edits properties of the selected node.
- **Bottom panel:** Folded by default; hosts the debug console, animation editor, audio mixer, and more.

### The Five Main Screens
1. **2D:** Used for 2D games and all user interfaces.
2. **3D:** Meshes, lights, and 3D level design.
3. **Game:** Runs your project inside the editor for testing, pausing, and real-time adjustments (changes are not saved when stopped).
4. **Script:** Code editor with debugger, auto-completion, and built-in class reference.
5. **Asset Store / Asset Library:** Repository of user-submitted addons, scripts, tools, and resources.

### Integrated Class Reference
Search offline inside the editor via:
- `F1` (`Opt + Space` on macOS)
- **Search Help** button in the top-right of the Script screen
- **Help > Search Help**
- `Ctrl + Click` (`Cmd + Click` on macOS) on a class, function, or built-in variable in code
- Right-click a node → **Open Documentation** (or **Lookup Symbol** in the script editor)

## 6. Learning new features (`learning_new_features.rst`)

### Making the Most of the Manual & Class Reference
- The **user manual** covers concepts, features, and editor workflows.
- The **class reference** documents the scripting API (inheritance hierarchy, summary, properties, methods, signals, enums, constants, and manual links).

### Learning to Think Like a Programmer
Free beginner resources recommended:
1. *Learn GDScript From Zero* (GDQuest) — desktop or browser.
2. *Automate The Boring Stuff With Python* by Al Sweigart.

### Learning with the Community
Ask questions on the **Godot Forum** (https://forum.godotengine.org/) or other official communities. When asking for help, include:
1. Your **goal** (what you are trying to achieve design-wise).
2. The **exact error message** (copied from the Debugger panel).
3. A **code sample** shared as text (or Pastebin for long files).
4. A **screenshot of your Scene dock** alongside your code.
5. A **video** of the issue if helpful (e.g., OBS Studio, Screen to GIF).
6. Your **Godot version** (especially if not using a stable release).

## 7. Godot's design philosophy (`godot_design_philosophy.rst`)

Core pillars of Godot's design:

- **Object-oriented design and composition:** Compose/aggregate nested scenes (like `BlinkingLight` inside `BrokenLantern` inside a city) and **inherit** from any scene (e.g., `Magician` extending `Character`). Nodes form an inheritance tree (e.g., `Sprite2D` → `Node2D` → `CanvasItem` → `Node`) rather than component bags.
- **All-inclusive package:** Dedicated tools for scripting, animation, tilemaps, shaders, debugging, profiling, and hot-reloading. External tools are still supported via import plugins. GDScript integrates tightly with the engine; GDExtension supports C, C++, Rust, D, Haxe, and Swift.
- **Open source:** Fully MIT-licensed. Free to download, use, modify, or share with no strings attached. Full stack traces even for engine errors.
- **Community-driven:** Guided by user needs and open discussions, with thousands of contributors alongside core developers.
- **The Godot editor is a Godot game:** Built on the engine's own UI system (written in C++ and statically compiled). With `@tool`, you can run GDScript code directly inside the editor to build plugins and custom tools.
- **Separate 2D and 3D engines:** Dedicated renderers where the base unit for 2D scenes is **pixels**. You can still render 2D in 3D, 3D in 2D, and overlay 2D UI on 3D worlds.