# FSAE SolidWorks CAD: Four-Bar Linkage and Tube Frame

SolidWorks work from my onboarding with Caltech Racing (Formula SAE): a four-bar linkage designed to a written spec, and a triangulated steel tube frame modeled with weldments.

## 1. Four-bar linkage

![Four-bar linkage moving through its range](media/four-bar-motion.gif)

| Rear view | Top view |
|---|---|
| ![Rear view showing clevis ends and pins](media/four-bar-rear.png) | ![Top view showing the bolt-pattern flange](media/four-bar-top.png) |

I designed this assembly to a written spec, and it is mated to move through its full range of motion.

| Link | Construction | Eye-to-eye length | Ends |
|---|---|---|---|
| A (fixed) | 10 ga steel sheet metal, 90° bend | 6 in between pivots | Pivot points for B and C on one flange; 4 × ¼ in clearance holes on a 2 in radius bolt circle on the other |
| B | Threaded rod with clevises | 6 in | Clevis at both ends (McMaster-Carr 6071K41 style) |
| C | Threaded rod with clevises | 5 in | Clevis at both ends |
| D | Rod with plain rod ends | 6 in | Plain rod end at both ends (McMaster-Carr 4543T31 style) |

**Design decisions**
- **An L-shaped bracket for link A.** The spec needs the bolt pattern's plane to be normal to the direction toward link D. Bending the 10 ga plate 90° puts the B and C pivots on one flange and the bolt pattern on the other, so the bolt face points toward D and can mount flat to a surface.
- **Bolt pattern.** Four ¼ in clearance holes on a 2 in radius circle, spaced 90° apart. That makes a square with about 2.83 in sides.
- **Off-the-shelf ends.** B and C use clevis ends, and D uses plain rod ends, modeled on McMaster-Carr parts. Using standard catalog hardware means the linkage could be built from parts you can buy, and threaded ends let each link's length be adjusted.
- **Clevis to rod end.** At the B–D and C–D joints, D's rod-end eye sits inside the clevis on the same pin, so each joint is a single clean pivot with a pin through both parts.
- **Mates.** Each pivot is a concentric mate plus a coincident or width mate to locate the link. Only link A is fixed, so the assembly keeps one degree of freedom and moves freely, as the GIF shows.

**Grashof check.** The links are 6, 6, 5 and 6 in, with s = 5 and l = 6. Since s + l = 11 ≤ p + q = 12, the linkage meets the Grashof condition. The shortest link (C) is next to the fixed link (A), so the linkage works as a crank-rocker: C can rotate fully while B rocks back and forth.

## 2. Triangulated tube frame (weldments)

| Top | Front |
|---|---|
| ![Frame, top view with mounting pads](media/frame-top.png) | ![Frame, front view](media/frame-front.png) |
| **Side** | **Bottom** |
| ![Frame, side view showing triangulation](media/frame-side.png) | ![Frame, bottom view](media/frame-bottom.png) |

<p align="center"><img src="media/frame-gusset.png" alt="Close-up of a base corner: gusset plate, trimmed tube joint and mounting pad" width="420"></p>

*A base corner up close: the 3 mm triangular gusset between the tubes, the trimmed joint where the diagonal meets the base tube, and a 45 × 45 × 8 mm mounting pad.*

A 300 × 240 × 220 mm triangulated load frame, modeled from a 3D-sketch skeleton. It uses 1 in OD × 0.065 in wall round tube from the ANSI inch weldment library (about Ø25.4 × 1.6 mm). The material is called out on the drawing as 4130 steel, an exercise assumption.

- 3D-sketch skeleton: a rectangular base, four diagonals rising to a 140 mm upper cross-member, and two members meeting at a central load point
- Structural Member weldments with 10 members in 3 groups (base, diagonals, upper), so members with different orientations could be controlled separately
- Trim/Extend at the base joints, choosing which tube continues through each joint so it could actually be fabricated
- 45 × 45 × 8 mm mounting pads with Ø12 mm through-holes, and a 3 mm triangular gusset
- Cut list updated after trimming, and checked for member lengths and mass properties
- A3 engineering drawing with orthographic and isometric views: [`drawings/frame.pdf`](drawings/frame.pdf)

This part followed the team's guided tutorial (Caltech Racing General Onboarding, Tutorial 01). It taught me the weldment workflow: reference planes, 3D sketches, structural members, trim/extend, cut lists and drawings.

## Files
| Folder | Contents |
|---|---|
| `cad/` | STEP exports (open in any CAD program) |
| `drawings/` | PDF engineering drawings |
| `media/` | Renders and screenshots |

## Skills
SolidWorks parts, assemblies and drawings · sheet metal · weldments and cut lists · 3D sketching · mates and motion · working from a design spec

---
*These are onboarding exercises, not parts of a Caltech Racing vehicle.*
