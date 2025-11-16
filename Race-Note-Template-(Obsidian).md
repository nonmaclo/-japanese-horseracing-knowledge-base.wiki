# Race Note Template (Obsidian)

The standard structure for recording each race in this Knowledge Base.

---

## 🎯 Purpose

By keeping a consistent structure, analytics engines (Dataview, Python, SQL) can:

- Query races by any property (date, track, distance, etc.)
- Aggregate performance by track or class
- Build ROI–focused betting models
- Track improvement in “Good Points” vs. “Issues”

---

## 🧱 YAML Frontmatter Fields

| Field | Description | Example |
|---|---|---|
| date | Race date | 2025-11-15 |
| course | JRA racecourse name | Tokyo |
| surface | Turf / Dirt | Turf |
| distance | Distance in meters | 2000 |
| track_condition | Condition (per taxonomy) | Good (slightly soft) |
| class | JRA class | Maiden |
| win_odds | Official win odds | 4.1 |
| finish_pos | Finish position (1–*) | 4 |

Example:

```yaml
date: 2025-11-15
course: Tokyo
surface: Turf
distance: 2000
track_condition: Good (slightly soft)
class: Maiden
win_odds: 4.1
finish_pos: 4
```

---

## ✍️ Free-Text Memo Sections

Below the structured data, subjective evaluation is recorded manually:

```
Race Memo

Race Flow:
Good Points:
Issues:
```

> **Data = machine-readable**  
> **Memo = human insight** ✨

---

## 🔑 Best Practices

✔ Use consistent class/condition naming  
✔ Fill data right after the race (memory accuracy)  
✔ Rate “Good Points” on repeatable behaviors  
✔ “Issues” should be improvable causes, not excuses  

---

## 📌 Usage

- Place files under the `/races` folder
- **One file = one race**

This forms the foundation of a **living racing database** 🧠🏇
