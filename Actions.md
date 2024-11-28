# Actions (Attack, UsePotion, Flee) 🏃‍♂️⚔️💉
**Purpose:** Defines actions characters can take during the game (attacks, using potions, fleeing).

**Attributes:**  
Each action class (e.g., `AttackAction`, `UsePotionAction`, `FleeAction`) defines the execution logic for its corresponding action.

**Methods:**
- `perform()`: Defines how the action is executed (e.g., performing an attack, using a potion).

**Description:**  
Actions are mapped in the `actions` attribute of both `Hero` and `Enemy` classes, enabling easy execution during combat.
