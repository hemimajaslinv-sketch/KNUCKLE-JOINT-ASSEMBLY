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
