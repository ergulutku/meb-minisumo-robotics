# meb-minisumo-robotics
Engineering notes, control architecture, and team-lead breakdown from the MEB International Robot Competition (Mini Sumo, 16th &amp; 17th editions).

# MEB International Robot Competition — Mini Sumo

> Technical summary, control architecture, and engineering lessons from two consecutive seasons in the MEB International Robot Competition (Mini Sumo category).

---

## 📌 Overview
Mini Sumo is a high-speed autonomous robotics competition where compact robots must detect, engage, and push an opponent out of a circular *dohyo* ring while staying inside the white boundary line.

This repository documents the system architecture, sensor-filtering approach, state-based control logic, and hardware integration takeaways from two competition seasons.

---

## 🎯 Role & Competitive Results
- **16th Edition (2023–2024):** Team Captain — placed **16th out of 370 active robots**.
- **17th Edition (2024–2025):** Team Captain & Primary Software/Hardware Lead (*Horoz* team).
- **Focus Areas:** Embedded control logic, sensor fusion/filtering, power stability, mechanical packaging, and match strategy.

---

## ⚙️ System Architecture

The robot's autonomy loop is structured around fast, deterministic transitions rather than heavy computation:

### 1. Perception & Sensor Pipeline
- **Edge / Line Detection:** Fast polling routines on downward-facing reflective sensors with debounce logic to catch the white *dohyo* border reliably at high speed.
- **Opponent Tracking:** Short-range distance/proximity sensor fusion to identify opponent direction (front, left, right, diagonal) while rejecting transient reflections or lighting noise.

### 2. Decision & Control State Machine

| State | Trigger Condition | Robot Behavior |
| :--- | :--- | :--- |
| **`WAIT_START`** | Competition start module inactive | Idle with safety lock engaged |
| **`SEARCH`** | No opponent detected; inside ring | Sweep / arc pattern optimized for rapid lock-on |
| **`ENGAGE`** | Opponent confirmed within front/side sensors | Immediate vector alignment and controlled burst acceleration |
| **`EVADE_EDGE`** | White boundary line detected | High-priority interrupt: brake, reverse, and pivot back inward |

### 3. Hardware Integration & Testing
- **Chassis & Traction:** Low center of gravity, balanced weight distribution, and high-grip wheel/tire surfaces for head-to-head pushes.
- **Power Stability:** Accounting for battery voltage sag under stall current to prevent brownouts or erratic sensor readings during heavy contact.
- **Pre-Match Checklist:** Systematic bench tests verifying sensor thresholds under venue lighting before each tournament run.

---

## 🧩 Illustrative Control Logic (Pseudo-Code)

```c
// High-level match loop (illustrative pseudo-code only)
if (edge_detected()) {
    // Highest priority: never drive out of bounds
    execute_edge_recovery();
} else if (opponent_front()) {
    drive_forward(ENGAGE_SPEED);
} else if (opponent_left()) {
    pivot_left(TURN_SPEED);
} else if (opponent_right()) {
    pivot_right(TURN_SPEED);
} else {
    execute_search_pattern();
}

