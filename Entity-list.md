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

**Nearest Attackable Target:**

* Must see the target to attack (`must_see: true`)
* Targets **monsters** (entities with the “monster” family tag)
* Maximum detection distance: 100 blocks
* Moves at **2.5× normal walk speed** when approaching the target

```
        "minecraft:behavior.ranged_attack": {
          "priority": 3,
          "ranged_fov": 90.0,
          "attack_interval_max": 4.0,
          "attack_interval_min": 0.8,
          "attack_radius": 100
        },
```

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

**Nearest Attackable Target:**

* Must see the target to attack (`must_see: true`)
* Targets **monsters** (entities with the “monster” family tag)
* Maximum detection distance: 75 blocks
* Moves at **1.8× normal walk speed** when approaching the target

```
        "minecraft:behavior.ranged_attack": {
          "priority": 3,
          "ranged_fov": 90.0,
          "attack_interval_max": 4.3,
          "attack_interval_min": 1.3,
          "attack_radius": 75
        },
```

---

## 3. STRV 103

### General Info

* **Experience dropped on death:** 150 XP
* **Health:** 300 / 300 HP
* **Movement speed:** 0.3
* **Follow range:** 100 blocks

---

### Physical Attributes

* **Collision box:**

  * Width: 4 blocks
  * Height: 1.5 blocks

* **Hitbox:**

  * Width: 4 blocks
  * Height: 1.5 blocks
  * Pivot point: (0, 0.5, 0)

---

### Behavior

**Nearest Attackable Target:**

* Must see the target to attack (`must_see: true`)
* Targets **monsters** (entities with the “monster” family tag)
* Maximum detection distance: 100 blocks

```
        "minecraft:behavior.ranged_attack": {
          "priority": 3,
          "ranged_fov": 90.0,
          "attack_interval_max": 4.0,
          "attack_interval_min": 0.8,
          "attack_radius": 100
        },
```
