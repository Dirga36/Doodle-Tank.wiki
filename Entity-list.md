# Entity list

***

## 1. Tiger 1

<img width="1362" height="565" alt="tiger_1" src="https://github.com/user-attachments/assets/dff3b131-484b-4108-bf9b-333f67a08112" />

### General Info

* **Experience dropped on death:** 150 XP
* **Health:** 600 / 600 HP
* **Movement speed:** 0.2
* **Follow range:** 100 blocks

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

<img width="1362" height="565" alt="centurion_action_x" src="https://github.com/user-attachments/assets/a9c7c2aa-26ef-48ef-9451-680e4f1b14e2" />

### General Info

* **Experience dropped on death:** 100 XP
* **Health:** 400 / 400 HP
* **Movement speed:** 0.25
* **Follow range:** 75 blocks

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

## 3. Strv 103

### General Info

<img width="1362" height="559" alt="strv_103" src="https://github.com/user-attachments/assets/dd1ff52c-91ac-4ff2-a98c-eabf0fef5852" />

* **Experience dropped on death:** 150 XP
* **Health:** 300 / 300 HP
* **Movement speed:** 0.22
* **Follow range:** 100 blocks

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
