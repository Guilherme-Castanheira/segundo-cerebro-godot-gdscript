# GDScript Documentation — Complete Section

> Includes: `index.rst`, `gdscript_basics.rst`, `gdscript_advanced.rst`, `gdscript_exports.rst`, `gdscript_documentation_comments.rst`, `gdscript_styleguide.rst`, `static_typing.rst`, `warning_system.rst`, `gdscript_format_string.rst`

---

## 1. Index (`index.rst`)

GDScript
========

Topics covered in this section:
- `gdscript_basics`
- `gdscript_advanced`
- `gdscript_exports`
- `gdscript_documentation_comments`
- `gdscript_styleguide`
- `static_typing`
- `warning_system`
- `gdscript_format_string`

---

## 2. GDScript reference (`gdscript_basics.rst`)

GDScript is a high-level, object-oriented, imperative, and gradually typed programming language built for Godot. It uses an indentation-based syntax similar to Python. Its goal is to be optimized for and tightly integrated with Godot Engine, allowing great flexibility for content creation and integration.

GDScript is entirely independent from Python and is not based on it.

### Example of GDScript

```gdscript
# Everything after "#" is a comment.
# A file is a class!

# (optional) icon to show in the editor dialogs:
@icon("res://path/to/optional/icon.svg")

# (optional) class definition:
class_name MyClass

# Inheritance:
extends BaseClass


# Member variables.
var a = 5
var s = "Hello"
var arr = [1, 2, 3]
var dict = {"key": "value", 2: 3}
var other_dict = {key = "value", other_key = 2}
var typed_var: int
var inferred_type := "String"

# Constants.
const ANSWER = 42
const THE_NAME = "Charly"

# Enums.
enum {UNIT_NEUTRAL, UNIT_ENEMY, UNIT_ALLY}
enum Named {THING_1, THING_2, ANOTHER_THING = -1}

# Built-in vector types.
var v2 = Vector2(1, 2)
var v3 = Vector3(1, 2, 3)


# Function, with a default value for the last parameter.
func some_function(param1, param2, param3 = 123):
    const local_const = 5

    if param1 < local_const:
        print(param1)
    elif param2 > 5:
        print(param2)
    else:
        print("Fail!")

    for i in range(20):
        print(i)

    while param2 != 0:
        param2 -= 1

    match param3:
        3:
            print("param3 is 3!")
        _:
            print("param3 is not 3!")

    var local_var = param1 + 3
    return local_var


# Functions override functions with the same name on the base/super class.
# If you still want to call them, use "super":
func something(p1, p2):
    super(p1, p2)


# It's also possible to call another function in the super class:
func other_something(p1, p2):
    super.something(p1, p2)


# Inner class
class Something:
    var a = 10


# Constructor
func _init():
    print("Constructed!")
    var lv = Something.new()
    print(lv.a)
```

### Identifiers

Any string that restricts itself to alphabetic characters (`a` to `z` and `A` to `Z`), digits (`0` to `9`) and `_` qualifies as an identifier. Additionally, identifiers must not begin with a digit. Identifiers are case-sensitive (`foo` is different from `FOO`).

Identifiers may also contain most Unicode characters part of UAX#31. Unicode characters that are considered "confusable" for ASCII characters and emoji are not allowed in identifiers.

### Keywords

| Keyword | Description |
| --- | --- |
| `if` / `elif` / `else` | Conditional statements. |
| `for` / `while` | Loop statements. |
| `match` / `when` | Pattern matching and pattern guards. |
| `break` / `continue` | Loop control. |
| `pass` | No-op statement placeholder. |
| `return` | Returns a value from a function. |
| `class` / `class_name` / `extends` | Class definitions and inheritance. |
| `is` / `in` / `as` | Type check, membership/iteration, type cast. |
| `self` / `super` | Current instance / parent method scope. |
| `signal` / `func` / `static` / `const` / `enum` / `var` | Declarations. |
| `breakpoint` | Persistent debugger breakpoint in script. |
| `preload` | Preloads a class or variable at compile time. |
| `await` / `yield` | Coroutine/signal wait (`yield` kept for transition). |
| `assert` | Debug-only condition assertion. |
| `void` | Function returns no value. |
| `PI` / `TAU` / `INF` / `NAN` | Math constants. |

### Operators (Precedence order)

1. `(` `)` Grouping
2. `x[index]` Subscription
3. `x.attribute` Attribute reference
4. `foo()` Function call
5. `await x` Awaiting signals or coroutines
6. `x is Node` / `x is not Node` Type checking
7. `x ** y` Power (left-associative)
8. `~x` Bitwise NOT
9. `+x` / `-x` Identity / Negation
10. `x * y` / `x / y` / `x % y` Multiplication / Division / Remainder (Note: integer division for two `int`s; `%` is `int` only, use `fmod()`/`posmod()`/`fposmod()` as needed)
11. `x + y` / `x - y` Addition (or Concatenation) / Subtraction
12. `x << y` / `x >> y` Bit shifting
13. `x & y`, `x ^ y`, `x | y` Bitwise AND / XOR / OR
14. `==`, `!=`, `<`, `>`, `<=`, `>=` Comparison (use `is_equal_approx()` / `is_zero_approx()` for floats)
15. `in` / `not in` Inclusion checking
16. `not x` (`!x`), `and` (`&&`), `or` (`||`) Boolean operators (prefer plain English)
17. `true_expr if cond else false_expr` Ternary if/else (right-associative)
18. `x as Node` Type casting
19. `=`, `+=`, `-=`, `*=`, `/=`, `**=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=` Assignment

### Literals

- `null`, `false`, `true`
- Integers: `45`, `0x8f51`, `0b101010` (underscores allowed: `12_345_678`)
- Floats: `3.14`, `58.1e-10`
- Strings: `"Hello"`, `'Hi'`, `"""Hello"""`, `'''Hi'''`, raw strings `r"Hello"`, `r'Hi'`, `r"""..."""`
- `StringName`: `&"name"`
- `NodePath`: `^"Node/Label"`
- Shorthands (not true literals): `$NodePath` (`get_node("NodePath")`), `%UniqueNode` (`get_node("%UniqueNode")`)

### Annotations

Annotations start with `@` and modify scripts, declarations, or statements:
- `@export`, `@export_range(...)`, etc.
- `@onready`: defers member variable initialization until `_ready()` is called. (Do not combine `@onready` with `@export` on the same variable—triggers `ONREADY_WITH_EXPORT`.)

### Comments & Code Regions

- `#` single-line comment. Highlighted markers (case-sensitive):
  - Critical: `ALERT`, `ATTENTION`, `CAUTION`, `CRITICAL`, `DANGER`, `SECURITY`
  - Warning: `BUG`, `DEPRECATED`, `FIXME`, `HACK`, `TASK`, `TBD`, `TODO`, `WARNING`
  - Notice: `INFO`, `NOTE`, `NOTICE`, `TEST`, `TESTING`
- `##` documentation comment (placed directly above a documentable item or at top of script).
- Code regions (no space between `#` and keyword):
```gdscript
#region Description
...
#endregion
```

### Line Continuation

Use backslash `\` at end of line or wrap expressions in parentheses `()`.

### Built-in Types

- **Basic:** `null`, `bool`, `int` (64-bit), `float` (64-bit; vector types & `PackedFloat32Array` store 32-bit), `String`, `StringName`, `NodePath`.
- **Vector / Transform:** `Vector2`, `Vector2i`, `Rect2`, `Vector3`, `Vector3i`, `Vector4`, `Vector4i`, `Transform2D`, `Plane`, `Quaternion`, `AABB`, `Basis`, `Transform3D`.
- **Engine:** `Color`, `RID`, `Object`.
- **Containers (passed by reference):**
  - `Array` & typed `Array[Type]` (nested typed arrays like `Array[Array[int]]` are not supported; use `assign()` to copy between compatible typed arrays).
  - Packed arrays: `PackedByteArray`, `PackedInt32Array`, `PackedInt64Array`, `PackedFloat32Array`, `PackedFloat64Array`, `PackedStringArray`, `PackedVector2Array`, `PackedVector3Array`, `PackedVector4Array`, `PackedColorArray`.
  - `Dictionary` & typed `Dictionary[KeyType, ValueType]` (Godot 4.4+; supports Lua-style `{ key = "value" }`).
- **Callables & Signals:** `Signal`, `Callable` (call with `.call()`).

### Variables, Static Variables & Casting

- Scope priority: local → class member → global.
- Initialization order:
  1. Default values (`null`, `0`, `false`, etc.)
  2. Variable initializers top-to-bottom (except `@onready` for Nodes)
  3. `_init()`
  4. Exported values assigned (scenes/resources)
  5. `@onready` variables initialized (Nodes)
  6. `_ready()` (Nodes)
- `static var`: belongs to class, shared across instances. Cannot use `@export`, `@onready`, or be local.
- `@static_unload`: top of script before `class_name`/`extends` (note: currently scripts are not freed due to a bug).
- Casting with `as`: returns `null` for incompatible object types; converts or errors for built-in types.

### Constants & Enums

```gdscript
const A = 5
const B: Vector2 = Vector2()

enum {TILE_BRICK, TILE_FLOOR, TILE_SPIKE, TILE_TELEPORT}
enum State {STATE_IDLE, STATE_JUMP = 5, STATE_SHOOT}
```
Named enums act like constant Dictionaries (`State.keys()`, `State.values()`).

### Functions

- Default values on trailing parameters.
- Single-line functions allowed (`func square(a): return a * a`).
- Type hints and return type with `->`: non-`void` functions must return a value on every path.
- First-class `Callable` references (must invoke via `.call()`).
- **Lambda functions:** `var f := func (x: int) -> int: return x * 2`. Capture local variables by value once at creation (pass-by-reference containers share contents until reassigned).
- **Static functions:** `static func sum2(a, b): return a + b`. No access to instance members or `self`.
- **Variadic functions (Godot 4.5+):** `func my_func(a, b = 0, ...args):` collects extra args into an `Array`. Use `callv()` to pass an array as argument list.

### Control Flow

- `self`: current instance (also allows runtime dynamic member access).
- `if` / `elif` / `else`, ternary `a if cond else b`, `in` check.
- `while` with `break` / `continue`.
- `for`: iterates arrays, dictionaries (keys), strings, `range(...)`, `int` / `float`.
- `match`: type-strict (except `String` vs `StringName`), supports literals, expressions, wildcard `_`, bindings `var x`, array patterns `[var start, _, ..]`, dictionary patterns `{"name": "Dennis", ..}`, multiple comma-separated patterns, and `when` pattern guards.

### Classes, Inheritance & Memory

- `class_name MyClass extends Node` registers a global class (`@icon("...")` optional).
- `@abstract` (Godot 4.5+): defines abstract classes/methods that cannot be instantiated directly.
- `extends`: single inheritance only. Default base is `RefCounted`.
- `super(args)` / `super.other_func(args)`: call parent class methods. Do not override non-virtual engine methods.
- `_init()`: constructor; must call `super(...)` if parent `_init()` requires arguments.
- `_static_init()`: static constructor called when class loads.
- Inner classes: `class SomeInnerClass:` instantiated via `SomeInnerClass.new()`.
- `load()` (runtime) vs `preload()` (compile-time).
- Properties: `set(value):` / `get:` inline or `get = func, set = func`. Direct member access inside its own setter/getter avoids infinite recursion.
- `@tool`: runs script inside the editor.
- Memory management: `RefCounted` (and `Resource`) are reference-counted; `Node`/`Object` must be freed via `free()`/`queue_free()`. Use `weakref()` to break cycles and `is_instance_valid()` to check validity.

### Signals, Coroutines & Assert

```gdscript
signal health_changed(old_value, new_value)
health_changed.emit(old_health, health)
character_node.health_changed.connect(lifebar_node._on_Character_health_changed)
# Extra bound args:
character_node.health_changed.connect(callback.bind(character_node.name))
```
- `await signal_or_coroutine`: suspends until emitted/completed (single arg returned directly, multiple args as `Array`, none as `null`).
- `assert(condition, "Optional message")`: debug-only check; never put side effects inside `assert`.

---

## 3. GDScript: An introduction to dynamic languages (`gdscript_advanced.rst`)

GDScript is dynamically typed (with optional static typing).

### Pros & Cons of Dynamic Typing
- **Pros:** easy to start, fast to write/change, concise, no compilation to test, tiny runtime, duck-typing & polymorphism.
- **Cons:** lower performance than static languages, harder refactoring, runtime-only errors for some issues, less flexible autocomplete without type hints.

### Variables, Functions & References
- Untyped variables are `Variant`-like and change type on assignment.
- Base types (`int`, `float`, `String`, vectors) are passed by value; objects, arrays, dictionaries are passed by reference.

### Arrays & Dictionaries
- Dynamic untyped arrays can mix types, resize anytime, act as lists (`append`/`pop_front`) or sets (`in`).
- Dictionaries map any key to any value (hash table), ideal for sparse 2D grids (e.g. `board[Vector2(1, 1)]`) and Lua-style structs (`var d = { name = "John", age = 22 }`).

### Loops & Custom Iterators
- `for x in iterable`, `range(n)`, `range(b, n)`, `range(b, n, s)`.
- Custom iterators override `_iter_init(iter)`, `_iter_next(iter)`, and `_iter_get(iter)`.

### Duck Typing
"If it has the method `smash()`, call it regardless of class hierarchy":
```gdscript
func _on_object_hit(object):
    if object.has_method("smash"):
        object.smash()
```

---

## 4. GDScript exported properties (`gdscript_exports.rst`)

Exporting saves class member values with the scene/resource, transfers them over RPCs, and exposes them in the Inspector using `@export`.

### Basic Use

```gdscript
@export var number = 5
@export var count: int
@export var resource: Resource
@export var node: Node
```

Note: `@export` properties for `Resource` create load-time dependencies; use `@export_file` / `@export_file_path` for manual loading.

### Grouping Exports

- `@export_group("Group", "prefix_")`
- `@export_subgroup("Subgroup", "prefix_sub_")`
- `@export_category("Category")`
- Group toggle checkbox: `@export_custom(PROPERTY_HINT_GROUP_ENABLE, "") var group_enabled = false`

### Common Export Annotations

- **Paths & multiline:** `@export_file`, `@export_file("*.txt")`, `@export_dir`, `@export_global_file`, `@export_global_dir`, `@export_multiline`.
- **Input actions:** `@export_custom(PROPERTY_HINT_INPUT_NAME, "show_builtin,loose_mode") var my_input`.
- **Ranges:** `@export_range(min, max, step, "or_less", "or_greater", "exp", "hide_slider", "prefer_slider", "suffix:m", "radians_as_degrees", "degrees")`.
- **Linked vectors:** `@export_custom(PROPERTY_HINT_LINK, "suffix:px") var vector2_linked: Vector2 = Vector2(16, 16)`.
- **Easing:** `@export_exp_easing var transition_speed`.
- **Colors:** `@export var col: Color`, `@export_color_no_alpha var col: Color`.
- **Nodes & NodePaths:** `@export var btn: BaseButton`, `@export_node_path("Button", "TouchScreenButton") var path`.
- **Bit flags:** `@export_flags("Fire", "Water", "Earth", "Wind")`, `@export_flags("Self:4", "Allies:8")`, `@export_flags_2d_physics`, `render`, `navigation` (2D & 3D).
- **Enums:** `@export var x: NamedEnum`, `@export_enum("Warrior", "Magician", "Thief") var cls: int`, `@export_enum("Slow:30", "Fast:200")`, string enums.
- **Arrays:** `@export var ints: Array[int] = [1, 2, 3]`, `@export var scenes: Array[PackedScene] = []`, packed arrays initialized empty (`PackedVector3Array()`).
- **Storage only (hidden in Inspector):** `@export_storage var b`.
- **Custom:** `@export_custom(hint, hint_string) var prop`.
- **Clickable button in Inspector:** `@export_tool_button("Hello", "Callable") var hello_action = hello`.

### Tool Scripts & Early Reads

- In `@tool` scripts, call `notify_property_list_changed()` after modifying an exported variable from code so the Inspector updates.
- Reading an exported variable inside `_init()` returns the default value; read Inspector-set values in `_ready()` or in the property's setter.

---

## 5. GDScript documentation comments (`gdscript_documentation_comments.rst`)

Use `##` directly above a script member (or at top of script) to generate editor help docs and Inspector tooltips.

### Tags

- Script tags: `@tutorial: URL`, `@tutorial(Title): URL`, `@deprecated[: msg]`, `@experimental[: msg]`.
- Member tags: `@deprecated[: msg]`, `@experimental[: msg]`.
- Inline doc comments: `var my_var ## My variable.`
- Members starting with `_` are treated as private and hidden unless documented with `##`.

### BBCode in Doc Comments

- Links: `[Class]`, `[annotation Class.name]`, `[constant Class.name]`, `[enum Class.name]`, `[member Class.name]`, `[method Class.name]`, `[constructor Class.name]`, `[operator Class.name]`, `[signal Class.name]`, `[theme_item Class.name]`, `[param name]`.
- Formatting: `[br]`, `[lb]`, `[rb]`, `[b]`, `[i]`, `[u]`, `[s]`, `[color=...]`, `[font=...]`, `[img]`, `[url]`, `[center]`, `[kbd]`, `[code]`, `[codeblock lang=gdscript]...[/codeblock]` (use 4 spaces inside `[codeblock]`).

---

## 6. GDScript style guide (`gdscript_styleguide.rst`)

Inspired by Python's PEP 8. Consistency within a project is the top priority.

### Formatting

- **Encoding:** LF line endings, single LF at EOF, UTF-8 without BOM, **Tabs** for indentation.
- **Continuation lines:** 2 indent levels (except arrays, dictionaries, and enums which use 1 indent level).
- **Trailing commas:** use on last line of multiline arrays, dictionaries, and enums; omit on single-line lists.
- **Blank lines:** 2 blank lines around functions/classes; 1 blank line between logical sections inside functions.
- **Line length:** under 100 chars (ideally under 80).
- **Statements:** one statement per line (exception: ternary operator). Wrap long conditions with parentheses and place `and`/`or` at the start of continuation lines.
- **Boolean operators:** prefer `and`, `or`, `not` over `&&`, `||`, `!`.
- **Comments:** space after `#`/`##` for text comments; no space for commented-out code or `#region`/`#endregion`.
- **Whitespace:** one space around operators and after commas; spaces inside single-line dict braces `{ key = "value" }`; no vertical alignment spaces.
- **Quotes:** prefer double quotes `"..."` unless single quotes reduce escapes.
- **Numbers:** keep leading/trailing zero (`0.234`, `13.0`), lowercase hex (`0xfb8c0b`), underscores for large numbers (`1_234_567_890`).

### Naming Conventions

| Type | Convention | Example |
| --- | --- | --- |
| File names | `snake_case` | `yaml_parser.gd` |
| Class names | `PascalCase` | `class_name YAMLParser` |
| Node names | `PascalCase` | `Camera3D`, `Player` |
| Functions / Variables | `snake_case` | `func load_level():`, `var particle_effect` |
| Signals (past tense) | `snake_case` | `signal door_opened` |
| Constants | `CONSTANT_CASE` | `const MAX_SPEED = 200` |
| Enum names (singular) | `PascalCase` | `enum Element` |
| Enum members | `CONSTANT_CASE` | `EARTH, WATER, AIR, FIRE` |

Prepend `_` to virtual, private functions, and private variables.

### Recommended Code Order

```text
01. @tool, @icon, @static_unload
02. class_name
03. extends
04. ## doc comment
05. signals
06. enums
07. constants
08. static variables
09. @export variables
10. remaining regular variables
11. @onready variables
12. _static_init()
13. remaining static methods
14. overridden built-in virtual methods (_init, _enter_tree, _ready, _process, _physics_process, others)
15. overridden custom methods
16. remaining methods
17. inner classes
```

---

## 7. Static typing in GDScript (`static_typing.rst`)

Optional static typing detects errors before runtime, improves autocomplete, self-documents code, and boosts performance via optimized opcodes.

### Syntax & Type Hints

- Explicit: `var damage: float = 10.5`, `func sum(a: float = 0.0, b: float = 0.0) -> float:`
- Inferred: `var damage := 10.5`
- Allowed hints: `Variant`, `void` (return only), built-in types, native classes, global `class_name` classes, inner classes, enums (stored as `int`), preloaded class/enum constants.
- **Covariance & contravariance (Liskov substitution):** subclasses may override with a more specific return type (subtype) and a less specific parameter type (supertype).
- **Typed collections:** `Array[int]`, `Dictionary[String, int]`, typed loop vars `for name: String in names:`. Nested typed collections (`Array[Array[int]]`) are not supported.

### Type Casting & Safe Lines

- `as` casts silently to `null` on mismatch for objects (convenient, but can hide bugs).
- Safer alternatives: check with `is` / `is not` or `assert(body is PlayerController)`.
- Green line numbers in the script editor indicate *safe lines*.

### Typed Global Scope Counterparts

Use typed methods for safe lines and performance:
- `abs()` → `absf()`, `absi()`, `Vector*.abs()`
- `ceil()` → `ceilf()`, `ceili()`, `Vector*.ceil()`
- `clamp()` → `clampf()`, `clampi()`, `Vector*.clamp()`, `Color.clamp()`
- `floor()` → `floorf()`, `floori()`, `Vector*.floor()`
- `lerp()` → `lerpf()`, `Vector*.lerp()`, `Color.lerp()`, `Quaternion.slerp()`, `Basis.slerp()`, `Transform*.interpolate_with()`
- `round()` → `roundf()`, `roundi()`, `Vector*.round()`
- `sign()` → `signf()`, `signi()`, `Vector*.sign()`
- `snapped()` → `snappedf()`, `snappedi()`, `Vector*.snapped()`

---

## 8. GDScript warning system (`warning_system.rst`)

Configure warnings in **Project Settings > Debug > GDScript** (enable **Advanced Settings**).
- Warnings appear in the script editor status bar and can be turned into errors in Project Settings.
- Ignore a single warning: `@warning_ignore("unused_variable")`
- Ignore across a region: `@warning_ignore_start("...")` and `@warning_ignore_restore("...")`

---

## 9. GDScript format strings (`gdscript_format_string.rst`)

Three ways to format strings:
1. Format strings: `"I have %s cats." % "3"`
2. `String.format()`: `"I have {0} cats.".format([3])`
3. Concatenation: `"I have " + str(3) + " cats."`

### Format Specifiers (`%`)

- Types: `%s` (String), `%c` (Unicode char), `%d` (decimal int), `%o` (octal int), `%x`/`%X` (hex lower/upper), `%f` (float), `%v` (vector).
- Modifiers: `+` (show sign), integer (padding; leading `0` pads with zeroes), `.` (decimal precision), `-` (right-pad), `*` (dynamic padding/precision via extra integer args).
- Escape literal `%` as `%%`.

### `String.format()` Method

- Supports Dictionary by key/index/mix and Array by index or no-index `{}`.
- Custom placeholders: infix `"{_}"`, postfix `"_%"`, prefix `"%_"`.
- Can be combined with `%` to control number precision: `"Hi, {0} v{version}".format({0:"Godette", "version":"%0.2f" % 3.114})`.