# Item 📦
**Purpose:** Represents an item in the game (e.g., potions, spellbooks).

**Attributes:**
- `uuid`: Unique identifier for the item.
- `name`, `description`, `icon`: Basic properties describing the item.
- `amount`: Number of times the item can be used.

**Methods:**
- `use()`: Defines what happens when the item is used (overridden by subclasses).
- `on_remove()`: Placeholder method for when an item is removed from the inventory.
- `__str__()`: Returns a string representation of the item.

**Description:**  
Items can be added to the hero’s inventory and used during the game. Subclasses (e.g., `Potion`) define the specific effects of the items.

---

# Potion (Subclass of Item) ⚗️
**Purpose:** A subclass of `Item` specifically for potions.

**Methods:**
- `use()`: Restores the hero's health to full when used.

**Description:**  
The `Potion` class extends the `Item` class and defines specific behavior for healing items.

