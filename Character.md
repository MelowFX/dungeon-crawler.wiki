# Character (Base Class) 👤
**Purpose:** Represents any character in the game (either a hero or an enemy).

**Attributes:**
- `name`: Character’s name.
- `health`, `health_max`: Health points and maximum health.
- `damage`: Damage the character can deal.
- `icon`: Visual representation of the character.
- `flee_chance`, `crit_chance`: Chance of fleeing or landing critical hits.
- `inventory`: An instance of the `Inventory` class to manage items.
- `actions`: A dictionary of available actions for the character (e.g., attack, flee).

**Methods:**
- `attack()`: Performs an attack on another character.
- `perform_action()`: Executes a specific action from the `actions` dictionary.
- `pre_damage()`: Checks any special behavior (e.g., dodging) before taking damage.
- `alive()`: Checks if the character is still alive (`health > 0`).

**Description:**  
The `Character` class serves as the base for both the `Hero` and `Enemy` classes.

---

# Hero (Subclass of Character) 🦸‍♂️
**Purpose:** Represents the player's character in the game.

**Attributes:**
- `xp`: Experience points earned by the hero.
- `dodge_chance`: Chance of dodging attacks.
- `actions`: A dictionary of actions (specific to the hero), such as attacking, using potions, and fleeing.

**Methods:**
- `prompt_name()`: Prompts the user for a hero name.
- `show_actions()`: Displays the available actions for the player to choose during combat.

**Description:**  
The `Hero` class extends the `Character` class and adds unique attributes and abilities such as gaining experience and using magical abilities.
