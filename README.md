# Experiment 1: Knuckle Joint

## 1. Aim

- Study the construction and function of a knuckle joint from its assembly drawing.
- Identify the parts and their materials from the parts list.
- Calculate the safe load the joint can carry by checking rod tension, pin shear, and crushing of the eye and fork.
- Compare the calculated design load with the load observed in a tensile test of the joint.

## 2. Apparatus

### Hardware

- Knuckle joint assembly: fork end (1), eye end (2), pin (3), collar (4), and taper pin (5)
- Universal Testing Machine (UTM) with tensile grips and a load cell
- Vernier caliper (0.02 mm least count) and micrometer (0.01 mm)
- Steel rule and scale
- Dial gauge (optional, for extension measurement)

### Software

- Python 3.8 or later (standard library only; no extra packages)
- Git and GitHub for version control

### Materials (from the parts list)

| Sl. No. | Name | Material | Qty. |
| --- | --- | --- | ---: |
| 1 | Fork end | Forged steel | 1 |
| 2 | Eye end | Forged steel | 1 |
| 3 | Pin | Mild steel | 1 |
| 4 | Collar | Mild steel | 1 |
| 5 | Taper pin | Mild steel | 1 |

## 3. Theory and dimensions

A knuckle joint connects two rods subjected to axial tensile load. The fork end and eye end are coupled by a pin, which is held in place by a collar and a taper pin. The joint is designed by checking the capacity of each component and using the smallest capacity as the design load.

For an axial load **P**, the standard failure checks used in this experiment are:

| Failure mode | Capacity formula | Dimensions |
| --- | --- | --- |
| Rod in tension | `P = σt × (π/4) × d²` | `d = 25 mm` |
| Pin in double shear | `P = 2 × τ × (π/4) × d₁²` | `d₁ = 24 mm` |
| Crushing of eye | `P = σc × d₁ × b` | `b = 28 mm` |
| Crushing of fork | `P = σc × d₁ × 2t` | `t = 18 mm` per arm |

The design load is the smallest of these four capacities.

### Dimensions read from the drawing

<img width="602" height="419" alt="image" src="https://github.com/user-attachments/assets/b9f9f71b-a100-44b1-9e52-ea03b3c135b3" />


| Feature | Dimension |
| --- | ---: |
| Rod diameter, `d` | 25 mm (φ25) |
| Pin diameter, `d₁` | 24 mm (φ24) |
| Eye outer radius | 24 mm (R24; outer diameter 48 mm) |
| Eye thickness, `b` | 28 mm |
| Fork arm thickness, `t` | 18 mm per arm (two arms) |
| Collar diameter | 38 mm (φ38) |
| Collar thickness | 12 mm |
| Taper pin diameter | 5 mm (φ5) |
| Taper pin length | 44 mm |
| Fork length | 104 mm |
| Eye length | 86 mm |

### Assumed allowable stresses

| Stress | Symbol | Assumed value |
| --- | --- | ---: |
| Tensile (forged steel rod) | `σt` | 75 MPa |
| Shear (pin) | `τ` | 60 MPa |
| Crushing | `σc` | 150 MPa |

Replace these assumed values with values from your course textbook or instructor's data sheet if they differ.

## 4. Procedure

### Part A: Drawing study

1. Study the assembly drawing and identify each of the five parts.
2. Note the main dimensions and record them in the table above.
3. Identify the locking arrangement: the taper pin passes through the collar to prevent the pin from sliding out.

### Part B: Analytical design (Python)

1. Clone this repository and run `python knuckle_joint.py`.
2. The program calculates the four capacities, identifies the governing mode, and computes stresses and factors of safety at the design load.
3. Results are printed to the console and saved to `results/design_results.csv`.

### Part C: Physical tensile test (optional lab)

1. Measure the rod and pin diameters with the micrometer at three locations each, then record the mean values.
2. Assemble the joint, insert the pin, fit the collar, and secure it with the taper pin.
3. Fix the fork end and eye end in the UTM grips.
4. Apply the load gradually at a constant rate (about 1 kN/min) and note the loads at yield and failure.
5. Repeat the test three times and record the readings.
6. Enter the mean failure load in `MEASURED_FAILURE_KN` and run the script to compute the percentage deviation.

### Part D: Analysis

- Compare the design load with the measured failure load.
- Identify which component failed in the test and whether it matches the governing mode in the calculation.
- Discuss possible reasons for any difference.

## 5. Source code

Save the following as `knuckle_joint.py`:

```python
"""
Experiment 1: Knuckle Joint - Design Load Analysis
--------------------------------------------------
Calculates the design load of a knuckle joint from its drawing dimensions
and the allowable stresses, checks each failure mode, and compares the
result with a measured failure load (if provided).

Usage:
    python knuckle_joint.py
"""

import csv
import math
import os

# ----------------------------------------------------------------------
# 1. Geometry (mm) - read from the assembly drawing
# ----------------------------------------------------------------------
GEOM = {
    "rod_dia": 25.0,         # d   : rod diameter (phi 25)
    "pin_dia": 24.0,         # d1  : pin / eye hole diameter (phi 24)
    "eye_thickness": 28.0,   # b   : thickness of eye (tongue)
    "fork_arm": 18.0,        # t   : thickness of each fork arm
    "collar_dia": 38.0,      # collar outer diameter (phi 38)
    "collar_thk": 12.0,      # collar thickness
    "taper_pin_dia": 5.0,    # taper pin diameter (phi 5)
}

# ----------------------------------------------------------------------
# 2. Allowable stresses (MPa) - assumed values, edit as required
# ----------------------------------------------------------------------
STRESS = {
    "tensile": 75.0,    # sigma_t : rod, forged steel
    "shear": 60.0,      # tau     : pin, mild steel
    "crushing": 150.0,  # sigma_c : bearing on eye and fork
}


# Optional: measured failure load from the UTM test (kN).
# Set to None if no physical test was carried out.
MEASURED_FAILURE_KN = 39.2


# ----------------------------------------------------------------------
# 3. Capacity equations (return load in N)
# ----------------------------------------------------------------------
def rod_tensile_capacity(d, sigma_t):
    """Load that causes tensile failure of the rod."""
    return sigma_t * math.pi / 4 * d ** 2


def pin_shear_capacity(d1, tau, sections=2):
    """Load that shears the pin (double shear: two cross-sections)."""
    return sections * tau * math.pi / 4 * d1 ** 2


def eye_crushing_capacity(d1, b, sigma_c):
    """Load that crushes the pin hole in the eye."""
    return sigma_c * d1 * b


def fork_crushing_capacity(d1, t, sigma_c, arms=2):
    """Load that crushes the pin holes in the two fork arms."""
    return sigma_c * d1 * arms * t


# ----------------------------------------------------------------------
# 4. Analysis
# ----------------------------------------------------------------------
def analyse():
    g, s = GEOM, STRESS

    A_rod = math.pi / 4 * g["rod_dia"] ** 2
    A_pin = math.pi / 4 * g["pin_dia"] ** 2

    capacities = {
        "Rod in tension": rod_tensile_capacity(g["rod_dia"], s["tensile"]),
        "Pin in double shear": pin_shear_capacity(g["pin_dia"], s["shear"]),
        "Eye crushing": eye_crushing_capacity(g["pin_dia"], g["eye_thickness"], s["crushing"]),
        "Fork crushing": fork_crushing_capacity(g["pin_dia"], g["fork_arm"], s["crushing"]),
    }

    P = min(capacities.values())
    governing = min(capacities, key=capacities.get)

    # Stresses developed at the design load P
    stresses = {
        "Rod tensile stress (MPa)": P / A_rod,
        "Pin shear stress (MPa)": P / (2 * A_pin),
        "Eye crushing stress (MPa)": P / (g["pin_dia"] * g["eye_thickness"]),
        "Fork crushing stress (MPa)": P / (g["pin_dia"] * 2 * g["fork_arm"]),
    }

    factors = {
        "Rod": s["tensile"] / stresses["Rod tensile stress (MPa)"],
        "Pin": s["shear"] / stresses["Pin shear stress (MPa)"],
        "Eye": s["crushing"] / stresses["Eye crushing stress (MPa)"],
        "Fork": s["crushing"] / stresses["Fork crushing stress (MPa)"],
    }

    return capacities, P, governing, stresses, factors


# ----------------------------------------------------------------------
# 5. Output
# ----------------------------------------------------------------------
def print_report(capacities, P, governing, stresses, factors):
    print("Knuckle Joint - Design Load Analysis")
    print("=" * 40)

    print("\nLoad capacity of each failure mode:")
    for name, cap in capacities.items():
        print(f"  {name:<22}: {cap:10.2f} N  ({cap / 1000:7.2f} kN)")

    print(f"\nDesign load P = {P:.2f} N ({P / 1000:.2f} kN)")
    print(f"Governing failure mode: {governing}")

    print("\nStresses at design load:")
    for name, val in stresses.items():
        print(f"  {name:<28}: {val:8.2f}")

    print("\nFactor of safety:")
    for name, val in factors.items():
        print(f"  {name:<6}: {val:6.2f}")


def save_csv(capacities, P, governing, path="results/design_results.csv"):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Failure mode", "Capacity (N)", "Capacity (kN)"])
        for name, cap in capacities.items():
            writer.writerow([name, round(cap, 2), round(cap / 1000, 2)])
        writer.writerow([])
        writer.writerow(["Design load (kN)", round(P / 1000, 2)])
        writer.writerow(["Governing mode", governing])
    print(f"\nResults saved to {path}")


def compare_with_test(P):
    if MEASURED_FAILURE_KN is None:
        print("\nNo measured failure load entered - skipping comparison.")
        return
    measured = MEASURED_FAILURE_KN
    design = P / 1000
    deviation = (measured - design) / design * 100
    print("\nComparison with UTM test:")
    print(f"  Design load   : {design:.2f} kN")
    print(f"  Measured load : {measured:.2f} kN")
    print(f"  Deviation     : {deviation:+.2f} %")


def main():
    capacities, P, governing, stresses, factors = analyse()
    print_report(capacities, P, governing, stresses, factors)
    save_csv(capacities, P, governing)
    compare_with_test(P)


if __name__ == "__main__":
    main()
```

### File structure

```text
knuckle-joint-experiment/
├── README.md
├── knuckle_joint.py
├── results/
│   └── design_results.csv        (generated)
└── data/
    └── observations.csv          (optional lab readings)
```

## 6. Sample output

Running `python knuckle_joint.py` with the assumed values above and the illustrative measured load of 39.20 kN produces:

```text
Knuckle Joint - Design Load Analysis
========================================

Load capacity of each failure mode:
  Rod in tension        :   36815.54 N  (  36.82 kN)
  Pin in double shear   :   54286.72 N  (  54.29 kN)
  Eye crushing          :  100800.00 N  ( 100.80 kN)
  Fork crushing         :  129600.00 N  ( 129.60 kN)

Design load P = 36815.54 N (36.82 kN)
Governing failure mode: Rod in tension

Stresses at design load:
  Rod tensile stress (MPa)    :    75.00
  Pin shear stress (MPa)      :    40.69
  Eye crushing stress (MPa)   :    54.78
  Fork crushing stress (MPa)  :    42.61

Factor of safety:
  Rod   :   1.00
  Pin   :   1.47
  Eye   :   2.74
  Fork  :   3.52

Results saved to results/design_results.csv

Comparison with UTM test:
  Design load   : 36.82 kN
  Measured load : 39.20 kN
  Deviation     : +6.46 %
```

The measured load of 39.20 kN is a placeholder for illustration. Replace it with your own UTM readings; set `MEASURED_FAILURE_KN = None` if no physical test was carried out.

## 7. Results and observations

| Parameter | Value |
| --- | ---: |
| Design load (rod in tension governs) | 36.82 kN |
| Pin shear capacity | 54.29 kN |
| Eye crushing capacity | 100.80 kN |
| Fork crushing capacity | 129.60 kN |
| Illustrative measured failure load (placeholder) | 39.20 kN |
| Deviation from design load (illustrative) | +6.46% |

The rod in tension is the weakest element under the assumed values. The pin factor of safety is about 1.5, while the eye and fork factors are above 2.5. The illustrative measured load is slightly above the calculated design load; actual test results may differ because of material properties, manufacturing tolerances, alignment, and the assumptions used for allowable stresses.

## 8. Conclusion

For the stated dimensions and assumed allowable stresses, the calculated design load is approximately **36.8 kN**, governed by rod tension. The pin, eye, and fork have higher calculated capacities under the failure checks included here. Compare this analytical value with actual UTM measurements and inspect the failed component to assess how well the model represents the tested joint.
