# Ecosystem Simulation in Python

> **Academic Integrity Notice:** This is university coursework (Fundamentals of Programming project). Do not copy or submit any part of it. You may view it and reference it with proper attribution to Yasiru Fernando.

An object-oriented 2D ecosystem and terrain simulation in **Python** featuring procedural/CSV-configured map rendering, entity placement, a UML class architecture (`UML_diagram.jpeg`), and a full project report (`Project_Report_22345563.pdf`).

---

## Project Structure

- `map.py`: Main simulation loop and terrain/environment rendering.
- `objects.py`: Object-oriented entity models and behaviors.
- `object_placement.py`: Spatial placement and collision/bounds helpers.
- `colours.csv`: Terrain/entity color palette configuration.
- `UML_diagram.jpeg`: System class diagram.
- `Project_Report_22345563.pdf`: Full design and testing report.

---

## Tech Stack

- **Language**: Python 3.10+
- **Libraries**: `matplotlib` / `numpy` (see imports in `map.py`)

---

## How to Run

```bash
python3 map.py
```

---

## What I Built & Learned

- Designed a modular OOP simulation from a UML class diagram, separating entity state (`objects.py`), placement rules (`object_placement.py`), and rendering (`map.py`).

---

## License

All Rights Reserved — see [LICENSE](LICENSE).
