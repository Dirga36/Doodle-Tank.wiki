# Entity list

## 1. Tiger 1

### General Info

* **Experience dropped on death:** 150 XP
* **Health:** 600 / 600 HP
* **Movement speed:** 0.2
* **Follow range:** 100 blocks

---

### Physical Attributes

* **Collision box:**

  * Width: 5 blocks
  * Height: 4 blocks

* **Hitbox:**

  * Width: 3.5 blocks
  * Height: 2 blocks
  * Pivot point: (0, 1.5, 0)

---

### Behavior

**Nearest Attackable Target (Priority 2):**

* Must see the target to attack (`must_see: true`)
* Targets **monsters** (entities with the “monster” family tag)
* Maximum detection distance: 100 blocks
* Moves at **2.5× normal walk speed** when approaching the target

---

## 2. Centurion Action X

### General Info

* **Experience dropped on death:** 100 XP
* **Health:** 400 / 400 HP
* **Movement speed:** 0.3
* **Follow range:** 75 blocks

---

### Physical Attributes

* **Collision box:**

  * Width: 1 block
  * Height: 4 blocks

* **Hitbox:**

  * Width: 4 blocks
  * Height: 1 block
  * Pivot point: (0, 2, 0)

---

### Behavior

**Nearest Attackable Target (Priority 2):**

* Must see the target to attack (`must_see: true`)
* Targets **monsters** (entities with the “monster” family tag)
* Maximum detection distance: 75 blocks
* Moves at **1.8× normal walk speed** when approaching the target

---
