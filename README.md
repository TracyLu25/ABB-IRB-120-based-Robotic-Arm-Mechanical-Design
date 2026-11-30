# 3-DOF Robotic Arm Mechanical Design (ABB IRB 120-based)

Mechanical CAD models (SolidWorks) and 2D engineering drawings (PDF) for a 3-DOF industrial robotic arm inspired by the **ABB IRB 120** geometry and datasheet specifications.

<p align="center">
  <img src="./images/robot_3_dof_preview.png" alt="3-DOF Robotic Arm SolidWorks 3D Model" width="420" />
</p>

## Project Overview

- **Reference Robot:** ABB IRB 120
- **Mechanical Design Scope:** Detailed internal drive structure for the first 3 degrees of freedom (base rotation, shoulder, and elbow — including motors, gearboxes, bearings, shafts, and toothed belt transmission), with external housing geometry modeled after the ABB IRB 120 reference form.
- **CAD Tool:** SolidWorks (3D assemblies, parts, and 2D manufacturing/assembly drawings)

## Repository Structure

```text
robot-3-dof/
├── images/
│   └── robot_3_dof_preview.png       # 3D CAD assembly preview
├── 2D_drawing/        # 14 PDF 2D engineering & assembly drawings
│   ├── A-801-00.pdf   # Overall assembly drawing
│   ├── B_*.pdf        # Base assembly, base link, rotary plate, electrical box cover
│   ├── L1_*.pdf       # Link 1 assembly & component drawings
│   ├── L2_*.pdf       # Link 2 structure, covers & connecting shaft drawings
│   └── L3_*.pdf       # Link 3 & pulley shaft drawings
└── 3D_DRAWING/        # 28 SolidWorks 3D CAD files (.SLDASM, .SLDPRT)
    ├── ROBOT_3_DOF.SLDASM            # Main 3-DOF robot assembly
    ├── A-801-00.SLDASM               # Overall assembly
    ├── B_assem.SLDASM                # Base sub-assembly
    ├── L1_assem.SLDASM               # Link 1 sub-assembly
    ├── L3_bo_truyen_dai_rang.SLDASM  # Link 3 toothed belt transmission sub-assembly
    └── *.SLDPRT                      # Individual mechanical parts, motors, gearboxes & bearings
```

## How to View

- **2D Drawings:** Open any PDF file inside [`2D_drawing/`](./2D_drawing) directly on GitHub or with any PDF viewer.
- **3D Models:** Open `3D_DRAWING/ROBOT_3_DOF.SLDASM` or `3D_DRAWING/A-801-00.SLDASM` in **SolidWorks** (keep all `.SLDPRT` and `.SLDASM` files in the same `3D_DRAWING/` directory to preserve assembly references).

## Author

- **Luu Khac Thao Trang** — Robotics & Artificial Intelligence Student, Ho Chi Minh City University of Technology and Engineering (HCM-UTE)
