### Purpose

This template standardizes how each race is recorded inside the Knowledge Base.  
By keeping a consistent structure, analytics engines (Dataview, Python, SQL) can:

- Query races by any property (date, track, distance, etc.)
    
- Aggregate performance by track or class
    
- Build ROI–focused betting models
    
- Automatically evaluate “good points vs. issues” over time
    

---

### YAML Frontmatter Fields

|Field|Description|Example|
|---|---|---|
|`date`|Race date|`2025-11-15`|
|`course`|Racecourse name (JRA standard)|`Tokyo`, `Hanshin`|
|`surface`|Turf / Dirt|`Turf`|
|`distance`|Distance in meters|`2000`|
|`track_condition`|Condition per taxonomy|`Good (slightly soft)`|
|`class`|JRA class system|`Maiden`|
|`win_odds`|Official win odds|`4.1`|
|`finish_pos`|Finish position (1–*)|`4`|

Example frontmatter snippet:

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

### Free-Text Memo Sections

Below the structured data, subjective evaluation is added manually:

```
Race Memo

Race Flow:
Good Points:
Issues:
```

This separation keeps **data = machine-readable**  
and **memo = human insight** ✨

Both parts matter for long-term performance improvement.

---

### Best Practices

✔ Keep class names and track conditions consistent  
✔ Fill data immediately after the race (memory accuracy)  
✔ Evaluate “Good Points” based on repeatable factors  
✔ Limit “Issues” to improvable causes (not bad luck only)

---

### Usage

Place this file under the `/races` folder.  
Each file = **one race**.

> This forms the foundation of a living racing database.

---