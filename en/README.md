# Mathematics in Motion

Technology will keep changing, and AI will keep evolving. A sound grasp of mathematics remains the foundation of engineering. With these core ideas, students can shape the future and take an active part in a fast-changing world.

[Skill tree](https://alevel-engineering-maths.xyh9979.com/en/#map) · [Contents](https://alevel-engineering-maths.xyh9979.com/en/#catalog) · [Courses](https://alevel-engineering-maths.xyh9979.com/en/#courses) · [All English notebooks](https://alevel-engineering-maths.xyh9979.com/en/notebooks.zip) · [Chinese edition](../README.md)

## Start with one parameter

1. Open a chapter in Colab. Google may ask you to sign in before running the code.
2. Change a value in the parameters cell and choose **Runtime → Run all**. Save a copy in Drive to keep your changes.
3. In P1.6, try moving the target from 70 mm to 10 mm. Look for the part of the workspace that the folded arm cannot reach.

The 101 chapters follow Pearson Edexcel International A Level Mathematics and Further Mathematics. Each notebook includes one related IAL question and a link to its source paper. A paraphrase keeps the original task and conditions. An adaptation changes the setting, data or task. Finite element analysis appears as an optional extension in five chapters.

To work offline, open a chapter in Jupyter with Python 3, NumPy and Matplotlib. The SO-101 project needs a separate Python 3.12 or later environment and LeRobot. It includes an installation cell for Colab.

[P1](#p1) · [P2](#p2) · [P3](#p3) · [P4](#p4) · [FP1](#fp1) · [FP2](#fp2) · [FP3](#fp3) · [M1](#m1) · [M2](#m2) · [M3](#m3) · [S1](#s1) · [S2](#s2) · [S3](#s3) · [D1](#d1) · [Line follower](#line-follower)

## SO-101 autonomous pick and place

[Ten interactive steps](https://alevel-engineering-maths.xyh9979.com/en/#courses/so101) · [Notebook](so101.ipynb) · [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/so101.ipynb)

Follow a block from pixels to joint angles. Train an ACT model on 50 simulated demonstrations, then compare it with a fixed replay at 16 held-out positions. The arm operates in simulation only. Download `so101-act.json` from Colab and load it into step 07 to try your own model.

## Robotics labs

Each of these notebooks has a self-contained robotics cell. You can run it on its own.

| Interactive lab | Notebook | Run |
|---|---|---|
| [Camera to robot base](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/frames) | [FP1.6](FP1.6.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.6.ipynb) |
| [Forward kinematics](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/forward) | [P3.4](P3.4.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.4.ipynb) |
| [Inverse kinematics](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/inverse) | [P1.6](P1.6.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.6.ipynb) |
| [Jacobian and singularities](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/singularity) | [FP1.5](FP1.5.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.5.ipynb) |
| [Cubic time scaling](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/trajectory) | [P1.8](P1.8.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.8.ipynb) |
| [Differential drive](https://alevel-engineering-maths.xyh9979.com/en/#courses/robotics/drive) | [P1.7](P1.7.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.7.ipynb) |

## P1

Pure Mathematics 1 · WMA11/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [P1.1 · Algebraic Expressions](P1.1.ipynb) | [CAD Hole Layout](https://alevel-engineering-maths.xyh9979.com/en/#P1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.1.ipynb) |
| [P1.2 · Quadratics](P1.2.ipynb) | [AI Bias Correction](https://alevel-engineering-maths.xyh9979.com/en/#P1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.2.ipynb) |
| [P1.3 · Equations and Inequalities](P1.3.ipynb) | [Sensor Spacing](https://alevel-engineering-maths.xyh9979.com/en/#P1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.3.ipynb) |
| [P1.4 · Graphs and Transformations](P1.4.ipynb) | [Signal Shifts](https://alevel-engineering-maths.xyh9979.com/en/#P1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.4.ipynb) |
| [P1.5 · Straight Line Graphs](P1.5.ipynb) | [Joystick Calibration](https://alevel-engineering-maths.xyh9979.com/en/#P1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.5.ipynb) |
| [P1.6 · Trigonometric Ratios](P1.6.ipynb) | [Robot Arm Reach](https://alevel-engineering-maths.xyh9979.com/en/#P1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.6.ipynb) |
| [P1.7 · Radians](P1.7.ipynb) | [Wheel Odometry](https://alevel-engineering-maths.xyh9979.com/en/#P1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.7.ipynb) |
| [P1.8 · Differentiation](P1.8.ipynb) | [Vehicle Speed](https://alevel-engineering-maths.xyh9979.com/en/#P1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.8.ipynb) |
| [P1.9 · Integration](P1.9.ipynb) | [Position from Velocity](https://alevel-engineering-maths.xyh9979.com/en/#P1.9) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P1.9.ipynb) |

## P2

Pure Mathematics 2 · WMA12/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [P2.1 · Algebraic Methods](P2.1.ipynb) | [Contour Intersections](https://alevel-engineering-maths.xyh9979.com/en/#P2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.1.ipynb) |
| [P2.2 · Coordinate Geometry in the (x, y) Plane](P2.2.ipynb) | [Edge Clearance](https://alevel-engineering-maths.xyh9979.com/en/#P2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.2.ipynb) |
| [P2.3 · Exponentials and Logarithms](P2.3.ipynb) | [Capacitor Discharge](https://alevel-engineering-maths.xyh9979.com/en/#P2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.3.ipynb) |
| [P2.4 · The Binomial Expansion](P2.4.ipynb) | [Bézier Curves](https://alevel-engineering-maths.xyh9979.com/en/#P2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.4.ipynb) |
| [P2.5 · Sequences and Series](P2.5.ipynb) | [Signal Smoothing](https://alevel-engineering-maths.xyh9979.com/en/#P2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.5.ipynb) |
| [P2.6 · Trigonometric Identities and Equations](P2.6.ipynb) | [Gripper Angles](https://alevel-engineering-maths.xyh9979.com/en/#P2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.6.ipynb) |
| [P2.7 · Differentiation](P2.7.ipynb) | [Package Capacity](https://alevel-engineering-maths.xyh9979.com/en/#P2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.7.ipynb) |
| [P2.8 · Integration](P2.8.ipynb) | [Electric Charge](https://alevel-engineering-maths.xyh9979.com/en/#P2.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P2.8.ipynb) |

## P3

Pure Mathematics 3 · WMA13/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [P3.1 · Algebraic Methods](P3.1.ipynb) | [Invalid Measurements](https://alevel-engineering-maths.xyh9979.com/en/#P3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.1.ipynb) |
| [P3.2 · Functions and Graphs](P3.2.ipynb) | [Sensor Saturation](https://alevel-engineering-maths.xyh9979.com/en/#P3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.2.ipynb) |
| [P3.3 · Trigonometric Functions](P3.3.ipynb) | [Oblique Ranging](https://alevel-engineering-maths.xyh9979.com/en/#P3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.3.ipynb) |
| [P3.4 · Trigonometric Addition Formulae](P3.4.ipynb) | [Two-link Kinematics](https://alevel-engineering-maths.xyh9979.com/en/#P3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.4.ipynb) |
| [P3.5 · Exponentials and Logarithms](P3.5.ipynb) | [RC Time Constant](https://alevel-engineering-maths.xyh9979.com/en/#P3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.5.ipynb) |
| [P3.6 · Differentiation](P3.6.ipynb) | [AI Gradient Update](https://alevel-engineering-maths.xyh9979.com/en/#P3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.6.ipynb) |
| [P3.7 · Integration](P3.7.ipynb) | [Current and Charge](https://alevel-engineering-maths.xyh9979.com/en/#P3.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.7.ipynb) |
| [P3.8 · Numerical Methods](P3.8.ipynb) | [Assembly Angles](https://alevel-engineering-maths.xyh9979.com/en/#P3.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P3.8.ipynb) |

## P4

Pure Mathematics 4 · WMA14/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [P4.1 · Proof](P4.1.ipynb) | [Floating-point Approximation](https://alevel-engineering-maths.xyh9979.com/en/#P4.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.1.ipynb) |
| [P4.2 · Partial Fractions](P4.2.ipynb) | [Circuit Response](https://alevel-engineering-maths.xyh9979.com/en/#P4.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.2.ipynb) |
| [P4.3 · Coordinate Geometry in the (x, y) Plane](P4.3.ipynb) | [CNC Toolpaths](https://alevel-engineering-maths.xyh9979.com/en/#P4.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.3.ipynb) |
| [P4.4 · Binomial Expansion](P4.4.ipynb) | [Dimension Estimates](https://alevel-engineering-maths.xyh9979.com/en/#P4.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.4.ipynb) |
| [P4.5 · Differentiation](P4.5.ipynb) | [Piston Speed](https://alevel-engineering-maths.xyh9979.com/en/#P4.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.5.ipynb) |
| [P4.6 · Integration](P4.6.ipynb) | [Tank Volume](https://alevel-engineering-maths.xyh9979.com/en/#P4.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.6.ipynb) |
| [P4.7 · Vectors](P4.7.ipynb) | [Camera Rays](https://alevel-engineering-maths.xyh9979.com/en/#P4.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/P4.7.ipynb) |

## FP1

Further Pure Mathematics 1 · WFM01/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [FP1.1 · Complex Numbers](FP1.1.ipynb) | [AC Signals](https://alevel-engineering-maths.xyh9979.com/en/#FP1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.1.ipynb) |
| [FP1.2 · Roots of Quadratic Equations](FP1.2.ipynb) | [Decay Modes](https://alevel-engineering-maths.xyh9979.com/en/#FP1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.2.ipynb) |
| [FP1.3 · Numerical Solutions of Equations](FP1.3.ipynb) | [Tool Contact](https://alevel-engineering-maths.xyh9979.com/en/#FP1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.3.ipynb) |
| [FP1.4 · Coordinate Systems](FP1.4.ipynb) | [Reflector Focus](https://alevel-engineering-maths.xyh9979.com/en/#FP1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.4.ipynb) |
| [FP1.5 · Matrices](FP1.5.ipynb) | [CAD Constraints](https://alevel-engineering-maths.xyh9979.com/en/#FP1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.5.ipynb) |
| [FP1.6 · Transformations Using Matrices](FP1.6.ipynb) | [Part Rotation](https://alevel-engineering-maths.xyh9979.com/en/#FP1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.6.ipynb) |
| [FP1.7 · Series](FP1.7.ipynb) | [Layered Materials](https://alevel-engineering-maths.xyh9979.com/en/#FP1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.7.ipynb) |
| [FP1.8 · Proof](FP1.8.ipynb) | [Hole Pattern Verification](https://alevel-engineering-maths.xyh9979.com/en/#FP1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP1.8.ipynb) |

## FP2

Further Pure Mathematics 2 · WFM02/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [FP2.1 · Inequalities](FP2.1.ipynb) | [Voltage Divider Design](https://alevel-engineering-maths.xyh9979.com/en/#FP2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.1.ipynb) |
| [FP2.2 · Series](FP2.2.ipynb) | [Net Change](https://alevel-engineering-maths.xyh9979.com/en/#FP2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.2.ipynb) |
| [FP2.3 · Complex Numbers](FP2.3.ipynb) | [Bolt Circles](https://alevel-engineering-maths.xyh9979.com/en/#FP2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.3.ipynb) |
| [FP2.4 · Further Argand Diagrams](FP2.4.ipynb) | [Signal Detection](https://alevel-engineering-maths.xyh9979.com/en/#FP2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.4.ipynb) |
| [FP2.5 · First-order Differential Equations](FP2.5.ipynb) | [Charging Curves](https://alevel-engineering-maths.xyh9979.com/en/#FP2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.5.ipynb) |
| [FP2.6 · Second-order Differential Equations](FP2.6.ipynb) | [Damper Vibration](https://alevel-engineering-maths.xyh9979.com/en/#FP2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.6.ipynb) |
| [FP2.7 · Maclaurin and Taylor Series](FP2.7.ipynb) | [Small-angle Error](https://alevel-engineering-maths.xyh9979.com/en/#FP2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.7.ipynb) |
| [FP2.8 · Polar Coordinates](FP2.8.ipynb) | [Laser Scanning](https://alevel-engineering-maths.xyh9979.com/en/#FP2.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP2.8.ipynb) |

## FP3

Further Pure Mathematics 3 · WFM03/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [FP3.1 · Hyperbolic Functions](FP3.1.ipynb) | [Cable Sag](https://alevel-engineering-maths.xyh9979.com/en/#FP3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.1.ipynb) |
| [FP3.2 · Further Coordinate Systems](FP3.2.ipynb) | [Elliptic Reflection](https://alevel-engineering-maths.xyh9979.com/en/#FP3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.2.ipynb) |
| [FP3.3 · Differentiation](FP3.3.ipynb) | [Cable Angle](https://alevel-engineering-maths.xyh9979.com/en/#FP3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.3.ipynb) |
| [FP3.4 · Integration](FP3.4.ipynb) | [Curve Length](https://alevel-engineering-maths.xyh9979.com/en/#FP3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.4.ipynb) |
| [FP3.5 · Vectors](FP3.5.ipynb) | [Robot Axis Spacing](https://alevel-engineering-maths.xyh9979.com/en/#FP3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.5.ipynb) |
| [FP3.6 · Further Matrix Algebra](FP3.6.ipynb) | [Point Cloud Axes](https://alevel-engineering-maths.xyh9979.com/en/#FP3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/FP3.6.ipynb) |

## M1

Mechanics 1 · WME01/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [M1.1 · Mathematical Models in Mechanics](M1.1.ipynb) | [Vehicle Models](https://alevel-engineering-maths.xyh9979.com/en/#M1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.1.ipynb) |
| [M1.2 · Constant Acceleration](M1.2.ipynb) | [Stopping Distance](https://alevel-engineering-maths.xyh9979.com/en/#M1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.2.ipynb) |
| [M1.3 · Vectors in Mechanics](M1.3.ipynb) | [Drone Heading](https://alevel-engineering-maths.xyh9979.com/en/#M1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.3.ipynb) |
| [M1.4 · Dynamics of a Particle Moving in a Straight Line](M1.4.ipynb) | [Starting Force](https://alevel-engineering-maths.xyh9979.com/en/#M1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.4.ipynb) |
| [M1.5 · Forces and Friction](M1.5.ipynb) | [Tyre Slip](https://alevel-engineering-maths.xyh9979.com/en/#M1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.5.ipynb) |
| [M1.6 · Momentum and Impulse](M1.6.ipynb) | [Impact Cushioning](https://alevel-engineering-maths.xyh9979.com/en/#M1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.6.ipynb) |
| [M1.7 · Statics of a Particle](M1.7.ipynb) | [Cable Tension](https://alevel-engineering-maths.xyh9979.com/en/#M1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.7.ipynb) |
| [M1.8 · Moments](M1.8.ipynb) | [Gripper Torque](https://alevel-engineering-maths.xyh9979.com/en/#M1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M1.8.ipynb) |

## M2

Mechanics 2 · WME02/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [M2.1 · Projectiles](M2.1.ipynb) | [Landing Point](https://alevel-engineering-maths.xyh9979.com/en/#M2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.1.ipynb) |
| [M2.2 · Variable Acceleration](M2.2.ipynb) | [Stage Positioning](https://alevel-engineering-maths.xyh9979.com/en/#M2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.2.ipynb) |
| [M2.3 · Centres of Mass](M2.3.ipynb) | [Battery Balance](https://alevel-engineering-maths.xyh9979.com/en/#M2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.3.ipynb) |
| [M2.4 · Work and Energy](M2.4.ipynb) | [Lift Power](https://alevel-engineering-maths.xyh9979.com/en/#M2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.4.ipynb) |
| [M2.5 · Impulses and Collisions](M2.5.ipynb) | [Rebound](https://alevel-engineering-maths.xyh9979.com/en/#M2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.5.ipynb) |
| [M2.6 · Statics of Rigid Bodies](M2.6.ipynb) | [Support Reactions](https://alevel-engineering-maths.xyh9979.com/en/#M2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M2.6.ipynb) |

## M3

Mechanics 3 · WME03/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [M3.1 · Kinematics](M3.1.ipynb) | [Motion with Resistance](https://alevel-engineering-maths.xyh9979.com/en/#M3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.1.ipynb) |
| [M3.2 · Elastic Strings and Springs](M3.2.ipynb) | [Spring Energy](https://alevel-engineering-maths.xyh9979.com/en/#M3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.2.ipynb) |
| [M3.3 · Dynamics](M3.3.ipynb) | [Gripper Vibration](https://alevel-engineering-maths.xyh9979.com/en/#M3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.3.ipynb) |
| [M3.4 · Circular Motion](M3.4.ipynb) | [Cornering Force](https://alevel-engineering-maths.xyh9979.com/en/#M3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.4.ipynb) |
| [M3.5 · Further Centres of Mass](M3.5.ipynb) | [Bracket Balance](https://alevel-engineering-maths.xyh9979.com/en/#M3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.5.ipynb) |
| [M3.6 · Statics of Rigid Bodies](M3.6.ipynb) | [Vehicle Tipping](https://alevel-engineering-maths.xyh9979.com/en/#M3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/M3.6.ipynb) |

## S1

Statistics 1 · WST01/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [S1.1 · Mathematical Modelling](S1.1.ipynb) | [AI Sorting Success](https://alevel-engineering-maths.xyh9979.com/en/#S1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.1.ipynb) |
| [S1.2 · Measures of Location and Spread](S1.2.ipynb) | [Positioning Precision](https://alevel-engineering-maths.xyh9979.com/en/#S1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.2.ipynb) |
| [S1.3 · Representations of Data](S1.3.ipynb) | [Air Quality Data](https://alevel-engineering-maths.xyh9979.com/en/#S1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.3.ipynb) |
| [S1.4 · Probability](S1.4.ipynb) | [False Alarms](https://alevel-engineering-maths.xyh9979.com/en/#S1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.4.ipynb) |
| [S1.5 · Correlation and Regression](S1.5.ipynb) | [Sensor Calibration](https://alevel-engineering-maths.xyh9979.com/en/#S1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.5.ipynb) |
| [S1.6 · Discrete Random Variables](S1.6.ipynb) | [Retry Time](https://alevel-engineering-maths.xyh9979.com/en/#S1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.6.ipynb) |
| [S1.7 · The Normal Distribution](S1.7.ipynb) | [Hole Size Yield](https://alevel-engineering-maths.xyh9979.com/en/#S1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S1.7.ipynb) |

## S2

Statistics 2 · WST02/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [S2.1 · Binomial Distributions](S2.1.ipynb) | [Grasp Success](https://alevel-engineering-maths.xyh9979.com/en/#S2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.1.ipynb) |
| [S2.2 · Poisson Distributions](S2.2.ipynb) | [Pulse Counting](https://alevel-engineering-maths.xyh9979.com/en/#S2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.2.ipynb) |
| [S2.3 · Approximations](S2.3.ipynb) | [Packet Errors](https://alevel-engineering-maths.xyh9979.com/en/#S2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.3.ipynb) |
| [S2.4 · Continuous Random Variables](S2.4.ipynb) | [Gripper Timeout](https://alevel-engineering-maths.xyh9979.com/en/#S2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.4.ipynb) |
| [S2.5 · Continuous Uniform Distribution](S2.5.ipynb) | [Sampling Delay](https://alevel-engineering-maths.xyh9979.com/en/#S2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.5.ipynb) |
| [S2.6 · Sampling and Sampling Distributions](S2.6.ipynb) | [Parts Inspection](https://alevel-engineering-maths.xyh9979.com/en/#S2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.6.ipynb) |
| [S2.7 · Hypothesis Testing](S2.7.ipynb) | [Testing Improvement](https://alevel-engineering-maths.xyh9979.com/en/#S2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S2.7.ipynb) |

## S3

Statistics 3 · WST03/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [S3.1 · Sampling](S3.1.ipynb) | [Image Sampling](https://alevel-engineering-maths.xyh9979.com/en/#S3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.1.ipynb) |
| [S3.2 · Combinations of Random Variables](S3.2.ipynb) | [Assembly Tolerances](https://alevel-engineering-maths.xyh9979.com/en/#S3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.2.ipynb) |
| [S3.3 · Estimators and Confidence Intervals](S3.3.ipynb) | [Measurement Uncertainty](https://alevel-engineering-maths.xyh9979.com/en/#S3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.3.ipynb) |
| [S3.4 · Central Limit Theorem and Testing the Mean](S3.4.ipynb) | [Algorithm Latency](https://alevel-engineering-maths.xyh9979.com/en/#S3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.4.ipynb) |
| [S3.5 · Correlation](S3.5.ipynb) | [Instrument Comparison](https://alevel-engineering-maths.xyh9979.com/en/#S3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.5.ipynb) |
| [S3.6 · Goodness of Fit and Contingency Tables](S3.6.ipynb) | [Lighting and Errors](https://alevel-engineering-maths.xyh9979.com/en/#S3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/S3.6.ipynb) |

## D1

Decision Mathematics 1 · WDM11/01

| Maths and code | Interactive experiment | Run |
|---|---|---|
| [D1.1 · Algorithms](D1.1.ipynb) | [Material Cutting](https://alevel-engineering-maths.xyh9979.com/en/#D1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.1.ipynb) |
| [D1.2 · Graphs and Networks](D1.2.ipynb) | [Maze Graphs](https://alevel-engineering-maths.xyh9979.com/en/#D1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.2.ipynb) |
| [D1.3 · Algorithms on Graphs](D1.3.ipynb) | [Robot Navigation](https://alevel-engineering-maths.xyh9979.com/en/#D1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.3.ipynb) |
| [D1.4 · Route Inspection](D1.4.ipynb) | [Weld Inspection](https://alevel-engineering-maths.xyh9979.com/en/#D1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.4.ipynb) |
| [D1.5 · The Travelling Salesman Problem](D1.5.ipynb) | [Drilling Order](https://alevel-engineering-maths.xyh9979.com/en/#D1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.5.ipynb) |
| [D1.6 · Critical Path Analysis](D1.6.ipynb) | [Project Duration](https://alevel-engineering-maths.xyh9979.com/en/#D1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.6.ipynb) |
| [D1.7 · Linear Programming](D1.7.ipynb) | [Production Planning](https://alevel-engineering-maths.xyh9979.com/en/#D1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/D1.7.ipynb) |

## Line follower

[Moving average delay](filter_lab.ipynb) · [Interactive lab](https://alevel-engineering-maths.xyh9979.com/en/filter) · [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/en/filter_lab.ipynb)

Source links point to the authors or publishers. PDF page references count pages from the start of the file.
