# 數學落地 · Mathematics in Motion

[English edition](en/README.md)

Pearson Edexcel International A Level Mathematics · 2026/27

> 無論科技如何革新、AI 如何演進，紮實的數學根基始終是工程學的根本。唯有掌握這些核心知識，學生才能真正駕馭未來，投入瞬息萬變的技術世界。

由 14 個單元、101 章數學出發，認識機械人、電子、機械設計與人工智能。另附循線車及 SO-101 自主抓取實驗。

[互動技能樹](https://alevel-engineering-maths.xyh9979.com/#map)　·　[全書目錄](https://alevel-engineering-maths.xyh9979.com/#catalog)　·　[專業課](https://alevel-engineering-maths.xyh9979.com/#courses)　·　[離線 Notebook 合集](https://alevel-engineering-maths.xyh9979.com/notebooks.zip)

## 從一個參數開始

1. 按表格內的 **Open in Colab**，直接開啟該章。執行程式時，Google 可能會要求登入。
2. 在「參數」格改一個值，再選「執行階段 → 全部執行」。想保留修改，可儲存副本。
3. 例如在 P1.6 把目標距離從 70 mm 調到 10 mm，圖中便會看到機械臂中央不能到達的區域。

各章都有一道與實驗相關的 IAL 題目和 Pearson 原卷出處。原題節譯和題型改編分別標明。各章另有 Python 程式、中文概念解釋和原文閱讀位置，可在安裝了 NumPy 和 Matplotlib 的 Jupyter 開啟。SO-101 專題另需 Python 3.12 或以上和 LeRobot，Colab 有安裝格。有限元素分析只出現在五章的選讀延伸。

[P1](#p1)　·　[P2](#p2)　·　[P3](#p3)　·　[P4](#p4)　·　[FP1](#fp1)　·　[FP2](#fp2)　·　[FP3](#fp3)　·　[M1](#m1)　·　[M2](#m2)　·　[M3](#m3)　·　[S1](#s1)　·　[S2](#s2)　·　[S3](#s3)　·　[D1](#d1)　·　[循線車](#filter)

## SO-101 自主抓取 · Autonomous pick and place

[十步互動圖](https://alevel-engineering-maths.xyh9979.com/#courses/so101)　·　[Notebook](so101.ipynb)　·　[Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/so101.ipynb)

由像素中心到關節角，用 50 段合成示範訓練 ACT，再在 16 個留出位置比較固定重播和模型預測。動作只在模擬中執行。從 Colab 下載 so101-act.json 後可在網頁第 07 步載入。

## 機械人實驗 · Robotics

下列各章的 Notebook 末段有一格可獨立執行的「機械人實驗」。由相機找到一件零件，跟着算出夾爪要去的位置，最後再看迷宮車怎樣轉彎。

| 互動圖 | 課本章號 | 在 Colab 執行 |
|---|---|---|
| [從相機到機械臂底座 · Camera to robot base](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/frames) | [FP1.6](FP1.6.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.6.ipynb) |
| [由關節角找夾爪位置 · Forward kinematics](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/forward) | [P3.4](P3.4.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.4.ipynb) |
| [同一個落點，兩種肘姿 · Inverse kinematics](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/inverse) | [P1.6](P1.6.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.6.ipynb) |
| [伸直時失去的方向 · Jacobian and singularities](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/singularity) | [FP1.5](FP1.5.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.5.ipynb) |
| [準時到達，輕輕停下 · Cubic time scaling](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/trajectory) | [P1.8](P1.8.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.8.ipynb) |
| [左右輪差多少才會轉彎？ · Differential drive](https://alevel-engineering-maths.xyh9979.com/#courses/robotics/drive) | [P1.7](P1.7.ipynb) | [Open in Colab](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.7.ipynb) |

## P1

純數學 1 · Pure Mathematics 1

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [P1.1 代數式 · Algebraic Expressions](P1.1.ipynb) | [CAD 底板孔位 · CAD Hole Layout](https://alevel-engineering-maths.xyh9979.com/#P1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.1.ipynb) |
| [P1.2 二次式 · Quadratics](P1.2.ipynb) | [AI 誤差校正 · AI Bias Correction](https://alevel-engineering-maths.xyh9979.com/#P1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.2.ipynb) |
| [P1.3 方程與不等式 · Equations and Inequalities](P1.3.ipynb) | [感測器間距 · Sensor Spacing](https://alevel-engineering-maths.xyh9979.com/#P1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.3.ipynb) |
| [P1.4 圖像與變換 · Graphs and Transformations](P1.4.ipynb) | [訊號平移 · Signal Shifts](https://alevel-engineering-maths.xyh9979.com/#P1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.4.ipynb) |
| [P1.5 直線圖像 · Straight Line Graphs](P1.5.ipynb) | [搖桿標定 · Joystick Calibration](https://alevel-engineering-maths.xyh9979.com/#P1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.5.ipynb) |
| [P1.6 三角比 · Trigonometric Ratios](P1.6.ipynb) | [機械臂可達範圍 · Robot Arm Reach](https://alevel-engineering-maths.xyh9979.com/#P1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.6.ipynb) |
| [P1.7 弧度 · Radians](P1.7.ipynb) | [車輪里程 · Wheel Odometry](https://alevel-engineering-maths.xyh9979.com/#P1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.7.ipynb) |
| [P1.8 微分 · Differentiation](P1.8.ipynb) | [小車測速 · Vehicle Speed](https://alevel-engineering-maths.xyh9979.com/#P1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.8.ipynb) |
| [P1.9 積分 · Integration](P1.9.ipynb) | [從速度還原位置 · Position from Velocity](https://alevel-engineering-maths.xyh9979.com/#P1.9) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P1.9.ipynb) |

## P2

純數學 2 · Pure Mathematics 2

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [P2.1 代數方法 · Algebraic Methods](P2.1.ipynb) | [輪廓交點 · Contour Intersections](https://alevel-engineering-maths.xyh9979.com/#P2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.1.ipynb) |
| [P2.2 平面坐標幾何 · Coordinate Geometry in the (x, y) Plane](P2.2.ipynb) | [圓孔邊距 · Edge Clearance](https://alevel-engineering-maths.xyh9979.com/#P2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.2.ipynb) |
| [P2.3 指數與對數 · Exponentials and Logarithms](P2.3.ipynb) | [電容放電 · Capacitor Discharge](https://alevel-engineering-maths.xyh9979.com/#P2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.3.ipynb) |
| [P2.4 二項展開 · The Binomial Expansion](P2.4.ipynb) | [Bézier 曲線 · Bézier Curves](https://alevel-engineering-maths.xyh9979.com/#P2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.4.ipynb) |
| [P2.5 數列與級數 · Sequences and Series](P2.5.ipynb) | [平滑讀數 · Signal Smoothing](https://alevel-engineering-maths.xyh9979.com/#P2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.5.ipynb) |
| [P2.6 三角恆等式與方程 · Trigonometric Identities and Equations](P2.6.ipynb) | [夾爪角度 · Gripper Angles](https://alevel-engineering-maths.xyh9979.com/#P2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.6.ipynb) |
| [P2.7 微分應用 · Differentiation](P2.7.ipynb) | [包裝容量 · Package Capacity](https://alevel-engineering-maths.xyh9979.com/#P2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.7.ipynb) |
| [P2.8 定積分 · Integration](P2.8.ipynb) | [累積電荷 · Electric Charge](https://alevel-engineering-maths.xyh9979.com/#P2.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P2.8.ipynb) |

## P3

純數學 3 · Pure Mathematics 3

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [P3.1 代數方法 · Algebraic Methods](P3.1.ipynb) | [量度失效點 · Invalid Measurements](https://alevel-engineering-maths.xyh9979.com/#P3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.1.ipynb) |
| [P3.2 函數與圖像 · Functions and Graphs](P3.2.ipynb) | [感測器飽和 · Sensor Saturation](https://alevel-engineering-maths.xyh9979.com/#P3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.2.ipynb) |
| [P3.3 三角函數 · Trigonometric Functions](P3.3.ipynb) | [斜視測距 · Oblique Ranging](https://alevel-engineering-maths.xyh9979.com/#P3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.3.ipynb) |
| [P3.4 三角加法公式 · Trigonometric Addition Formulae](P3.4.ipynb) | [雙關節定位 · Two-link Kinematics](https://alevel-engineering-maths.xyh9979.com/#P3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.4.ipynb) |
| [P3.5 指數與對數 · Exponentials and Logarithms](P3.5.ipynb) | [RC 時間常數 · RC Time Constant](https://alevel-engineering-maths.xyh9979.com/#P3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.5.ipynb) |
| [P3.6 微分 · Differentiation](P3.6.ipynb) | [AI 梯度更新 · AI Gradient Update](https://alevel-engineering-maths.xyh9979.com/#P3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.6.ipynb) |
| [P3.7 積分 · Integration](P3.7.ipynb) | [電流與電荷 · Current and Charge](https://alevel-engineering-maths.xyh9979.com/#P3.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.7.ipynb) |
| [P3.8 數值法 · Numerical Methods](P3.8.ipynb) | [求裝配角 · Assembly Angles](https://alevel-engineering-maths.xyh9979.com/#P3.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P3.8.ipynb) |

## P4

純數學 4 · Pure Mathematics 4

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [P4.1 證明 · Proof](P4.1.ipynb) | [浮點近似 · Floating-point Approximation](https://alevel-engineering-maths.xyh9979.com/#P4.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.1.ipynb) |
| [P4.2 部分分式 · Partial Fractions](P4.2.ipynb) | [電路響應 · Circuit Response](https://alevel-engineering-maths.xyh9979.com/#P4.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.2.ipynb) |
| [P4.3 平面坐標與參數方程 · Coordinate Geometry in the (x, y) Plane](P4.3.ipynb) | [CNC 刀具路徑 · CNC Toolpaths](https://alevel-engineering-maths.xyh9979.com/#P4.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.3.ipynb) |
| [P4.4 二項展開 · Binomial Expansion](P4.4.ipynb) | [尺寸近似 · Dimension Estimates](https://alevel-engineering-maths.xyh9979.com/#P4.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.4.ipynb) |
| [P4.5 微分 · Differentiation](P4.5.ipynb) | [活塞速度 · Piston Speed](https://alevel-engineering-maths.xyh9979.com/#P4.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.5.ipynb) |
| [P4.6 積分與微分方程 · Integration](P4.6.ipynb) | [水箱體積 · Tank Volume](https://alevel-engineering-maths.xyh9979.com/#P4.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.6.ipynb) |
| [P4.7 向量 · Vectors](P4.7.ipynb) | [相機視線 · Camera Rays](https://alevel-engineering-maths.xyh9979.com/#P4.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/P4.7.ipynb) |

## FP1

進階純數學 1 · Further Pure Mathematics 1

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [FP1.1 複數 · Complex Numbers](FP1.1.ipynb) | [交流訊號 · AC Signals](https://alevel-engineering-maths.xyh9979.com/#FP1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.1.ipynb) |
| [FP1.2 二次方程的根 · Roots of Quadratic Equations](FP1.2.ipynb) | [衰減模式 · Decay Modes](https://alevel-engineering-maths.xyh9979.com/#FP1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.2.ipynb) |
| [FP1.3 方程的數值解 · Numerical Solutions of Equations](FP1.3.ipynb) | [刀具接觸點 · Tool Contact](https://alevel-engineering-maths.xyh9979.com/#FP1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.3.ipynb) |
| [FP1.4 坐標系與圓錐曲線 · Coordinate Systems](FP1.4.ipynb) | [反射器聚焦 · Reflector Focus](https://alevel-engineering-maths.xyh9979.com/#FP1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.4.ipynb) |
| [FP1.5 矩陣 · Matrices](FP1.5.ipynb) | [CAD 草圖約束 · CAD Constraints](https://alevel-engineering-maths.xyh9979.com/#FP1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.5.ipynb) |
| [FP1.6 矩陣變換 · Transformations Using Matrices](FP1.6.ipynb) | [零件旋轉 · Part Rotation](https://alevel-engineering-maths.xyh9979.com/#FP1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.6.ipynb) |
| [FP1.7 級數 · Series](FP1.7.ipynb) | [分層材料量 · Layered Materials](https://alevel-engineering-maths.xyh9979.com/#FP1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.7.ipynb) |
| [FP1.8 證明 · Proof](FP1.8.ipynb) | [孔列驗證 · Hole Pattern Verification](https://alevel-engineering-maths.xyh9979.com/#FP1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP1.8.ipynb) |

## FP2

進階純數學 2 · Further Pure Mathematics 2

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [FP2.1 不等式 · Inequalities](FP2.1.ipynb) | [分壓器選值 · Voltage Divider Design](https://alevel-engineering-maths.xyh9979.com/#FP2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.1.ipynb) |
| [FP2.2 級數 · Series](FP2.2.ipynb) | [累積變化 · Net Change](https://alevel-engineering-maths.xyh9979.com/#FP2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.2.ipynb) |
| [FP2.3 進階複數 · Complex Numbers](FP2.3.ipynb) | [環形孔列 · Bolt Circles](https://alevel-engineering-maths.xyh9979.com/#FP2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.3.ipynb) |
| [FP2.4 進階阿根圖 · Further Argand Diagrams](FP2.4.ipynb) | [訊號判決 · Signal Detection](https://alevel-engineering-maths.xyh9979.com/#FP2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.4.ipynb) |
| [FP2.5 一階微分方程 · First-order Differential Equations](FP2.5.ipynb) | [充電曲線 · Charging Curves](https://alevel-engineering-maths.xyh9979.com/#FP2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.5.ipynb) |
| [FP2.6 二階微分方程 · Second-order Differential Equations](FP2.6.ipynb) | [避震器振動 · Damper Vibration](https://alevel-engineering-maths.xyh9979.com/#FP2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.6.ipynb) |
| [FP2.7 麥克勞林與泰勒級數 · Maclaurin and Taylor Series](FP2.7.ipynb) | [小角度誤差 · Small-angle Error](https://alevel-engineering-maths.xyh9979.com/#FP2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.7.ipynb) |
| [FP2.8 極坐標 · Polar Coordinates](FP2.8.ipynb) | [雷射掃描 · Laser Scanning](https://alevel-engineering-maths.xyh9979.com/#FP2.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP2.8.ipynb) |

## FP3

進階純數學 3 · Further Pure Mathematics 3

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [FP3.1 雙曲函數 · Hyperbolic Functions](FP3.1.ipynb) | [電纜下垂 · Cable Sag](https://alevel-engineering-maths.xyh9979.com/#FP3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.1.ipynb) |
| [FP3.2 進階坐標系 · Further Coordinate Systems](FP3.2.ipynb) | [橢圓反射 · Elliptic Reflection](https://alevel-engineering-maths.xyh9979.com/#FP3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.2.ipynb) |
| [FP3.3 微分 · Differentiation](FP3.3.ipynb) | [纜線傾角 · Cable Angle](https://alevel-engineering-maths.xyh9979.com/#FP3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.3.ipynb) |
| [FP3.4 積分 · Integration](FP3.4.ipynb) | [曲線備料 · Curve Length](https://alevel-engineering-maths.xyh9979.com/#FP3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.4.ipynb) |
| [FP3.5 向量 · Vectors](FP3.5.ipynb) | [機械臂軸距 · Robot Axis Spacing](https://alevel-engineering-maths.xyh9979.com/#FP3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.5.ipynb) |
| [FP3.6 進階矩陣代數 · Further Matrix Algebra](FP3.6.ipynb) | [點雲主方向 · Point Cloud Axes](https://alevel-engineering-maths.xyh9979.com/#FP3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/FP3.6.ipynb) |

## M1

力學 1 · Mechanics 1

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [M1.1 力學中的數學模型 · Mathematical Models in Mechanics](M1.1.ipynb) | [車身建模 · Vehicle Models](https://alevel-engineering-maths.xyh9979.com/#M1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.1.ipynb) |
| [M1.2 恆加速度 · Constant Acceleration](M1.2.ipynb) | [停車距離 · Stopping Distance](https://alevel-engineering-maths.xyh9979.com/#M1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.2.ipynb) |
| [M1.3 力學向量 · Vectors in Mechanics](M1.3.ipynb) | [無人機航向 · Drone Heading](https://alevel-engineering-maths.xyh9979.com/#M1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.3.ipynb) |
| [M1.4 直線上的質點動力學 · Dynamics of a Particle Moving in a Straight Line](M1.4.ipynb) | [起步推力 · Starting Force](https://alevel-engineering-maths.xyh9979.com/#M1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.4.ipynb) |
| [M1.5 力與摩擦 · Forces and Friction](M1.5.ipynb) | [輪胎打滑 · Tyre Slip](https://alevel-engineering-maths.xyh9979.com/#M1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.5.ipynb) |
| [M1.6 動量與衝量 · Momentum and Impulse](M1.6.ipynb) | [碰撞緩衝 · Impact Cushioning](https://alevel-engineering-maths.xyh9979.com/#M1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.6.ipynb) |
| [M1.7 質點靜力學 · Statics of a Particle](M1.7.ipynb) | [吊索張力 · Cable Tension](https://alevel-engineering-maths.xyh9979.com/#M1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.7.ipynb) |
| [M1.8 力矩 · Moments](M1.8.ipynb) | [夾爪力矩 · Gripper Torque](https://alevel-engineering-maths.xyh9979.com/#M1.8) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M1.8.ipynb) |

## M2

力學 2 · Mechanics 2

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [M2.1 拋體運動 · Projectiles](M2.1.ipynb) | [球體落點 · Landing Point](https://alevel-engineering-maths.xyh9979.com/#M2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.1.ipynb) |
| [M2.2 變加速度 · Variable Acceleration](M2.2.ipynb) | [滑台停位 · Stage Positioning](https://alevel-engineering-maths.xyh9979.com/#M2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.2.ipynb) |
| [M2.3 質心 · Centres of Mass](M2.3.ipynb) | [電池與重心 · Battery Balance](https://alevel-engineering-maths.xyh9979.com/#M2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.3.ipynb) |
| [M2.4 功與能 · Work and Energy](M2.4.ipynb) | [升降機功率 · Lift Power](https://alevel-engineering-maths.xyh9979.com/#M2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.4.ipynb) |
| [M2.5 衝量與碰撞 · Impulses and Collisions](M2.5.ipynb) | [物件反彈 · Rebound](https://alevel-engineering-maths.xyh9979.com/#M2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.5.ipynb) |
| [M2.6 剛體靜力學 · Statics of Rigid Bodies](M2.6.ipynb) | [支架反力 · Support Reactions](https://alevel-engineering-maths.xyh9979.com/#M2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M2.6.ipynb) |

## M3

力學 3 · Mechanics 3

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [M3.1 進階運動學 · Kinematics](M3.1.ipynb) | [阻力下的滑行 · Motion with Resistance](https://alevel-engineering-maths.xyh9979.com/#M3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.1.ipynb) |
| [M3.2 彈性繩與彈簧 · Elastic Strings and Springs](M3.2.ipynb) | [彈簧儲能 · Spring Energy](https://alevel-engineering-maths.xyh9979.com/#M3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.2.ipynb) |
| [M3.3 動力學 · Dynamics](M3.3.ipynb) | [夾爪振動 · Gripper Vibration](https://alevel-engineering-maths.xyh9979.com/#M3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.3.ipynb) |
| [M3.4 圓周運動 · Circular Motion](M3.4.ipynb) | [轉彎側向力 · Cornering Force](https://alevel-engineering-maths.xyh9979.com/#M3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.4.ipynb) |
| [M3.5 進階質心 · Further Centres of Mass](M3.5.ipynb) | [支架平衡點 · Bracket Balance](https://alevel-engineering-maths.xyh9979.com/#M3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.5.ipynb) |
| [M3.6 剛體平衡與傾覆 · Statics of Rigid Bodies](M3.6.ipynb) | [車身傾覆 · Vehicle Tipping](https://alevel-engineering-maths.xyh9979.com/#M3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/M3.6.ipynb) |

## S1

統計學 1 · Statistics 1

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [S1.1 數學建模 · Mathematical Modelling](S1.1.ipynb) | [AI 投放成效 · AI Sorting Success](https://alevel-engineering-maths.xyh9979.com/#S1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.1.ipynb) |
| [S1.2 集中與離散量 · Measures of Location and Spread](S1.2.ipynb) | [定位精度 · Positioning Precision](https://alevel-engineering-maths.xyh9979.com/#S1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.2.ipynb) |
| [S1.3 數據表示 · Representations of Data](S1.3.ipynb) | [空氣數據 · Air Quality Data](https://alevel-engineering-maths.xyh9979.com/#S1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.3.ipynb) |
| [S1.4 概率 · Probability](S1.4.ipynb) | [誤報判讀 · False Alarms](https://alevel-engineering-maths.xyh9979.com/#S1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.4.ipynb) |
| [S1.5 相關與回歸 · Correlation and Regression](S1.5.ipynb) | [感測器校準 · Sensor Calibration](https://alevel-engineering-maths.xyh9979.com/#S1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.5.ipynb) |
| [S1.6 離散隨機變量 · Discrete Random Variables](S1.6.ipynb) | [重試時間 · Retry Time](https://alevel-engineering-maths.xyh9979.com/#S1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.6.ipynb) |
| [S1.7 正態分布 · The Normal Distribution](S1.7.ipynb) | [孔徑良率 · Hole Size Yield](https://alevel-engineering-maths.xyh9979.com/#S1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S1.7.ipynb) |

## S2

統計學 2 · Statistics 2

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [S2.1 二項分布 · Binomial Distributions](S2.1.ipynb) | [夾取成功率 · Grasp Success](https://alevel-engineering-maths.xyh9979.com/#S2.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.1.ipynb) |
| [S2.2 泊松分布 · Poisson Distributions](S2.2.ipynb) | [脈衝計數 · Pulse Counting](https://alevel-engineering-maths.xyh9979.com/#S2.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.2.ipynb) |
| [S2.3 分布近似 · Approximations](S2.3.ipynb) | [封包錯誤 · Packet Errors](https://alevel-engineering-maths.xyh9979.com/#S2.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.3.ipynb) |
| [S2.4 連續隨機變量 · Continuous Random Variables](S2.4.ipynb) | [夾爪超時 · Gripper Timeout](https://alevel-engineering-maths.xyh9979.com/#S2.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.4.ipynb) |
| [S2.5 連續均勻分布 · Continuous Uniform Distribution](S2.5.ipynb) | [取樣延遲 · Sampling Delay](https://alevel-engineering-maths.xyh9979.com/#S2.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.5.ipynb) |
| [S2.6 抽樣與抽樣分布 · Sampling and Sampling Distributions](S2.6.ipynb) | [零件抽查 · Parts Inspection](https://alevel-engineering-maths.xyh9979.com/#S2.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.6.ipynb) |
| [S2.7 假設檢驗 · Hypothesis Testing](S2.7.ipynb) | [驗證改良 · Testing Improvement](https://alevel-engineering-maths.xyh9979.com/#S2.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S2.7.ipynb) |

## S3

統計學 3 · Statistics 3

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [S3.1 抽樣 · Sampling](S3.1.ipynb) | [影像抽樣 · Image Sampling](https://alevel-engineering-maths.xyh9979.com/#S3.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.1.ipynb) |
| [S3.2 隨機變量組合 · Combinations of Random Variables](S3.2.ipynb) | [裝配公差 · Assembly Tolerances](https://alevel-engineering-maths.xyh9979.com/#S3.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.2.ipynb) |
| [S3.3 估計量與置信區間 · Estimators and Confidence Intervals](S3.3.ipynb) | [量度不確定性 · Measurement Uncertainty](https://alevel-engineering-maths.xyh9979.com/#S3.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.3.ipynb) |
| [S3.4 中心極限定理與均值檢驗 · Central Limit Theorem and Testing the Mean](S3.4.ipynb) | [演算法延遲 · Algorithm Latency](https://alevel-engineering-maths.xyh9979.com/#S3.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.4.ipynb) |
| [S3.5 相關 · Correlation](S3.5.ipynb) | [儀器比較 · Instrument Comparison](https://alevel-engineering-maths.xyh9979.com/#S3.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.5.ipynb) |
| [S3.6 擬合優度與列聯表 · Goodness of Fit and Contingency Tables](S3.6.ipynb) | [光照與誤判 · Lighting and Errors](https://alevel-engineering-maths.xyh9979.com/#S3.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/S3.6.ipynb) |

## D1

決策數學 1 · Decision Mathematics 1

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [D1.1 算法 · Algorithms](D1.1.ipynb) | [材料切割 · Material Cutting](https://alevel-engineering-maths.xyh9979.com/#D1.1) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.1.ipynb) |
| [D1.2 圖與網絡 · Graphs and Networks](D1.2.ipynb) | [迷宮建圖 · Maze Graphs](https://alevel-engineering-maths.xyh9979.com/#D1.2) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.2.ipynb) |
| [D1.3 圖算法 · Algorithms on Graphs](D1.3.ipynb) | [機械人導航 · Robot Navigation](https://alevel-engineering-maths.xyh9979.com/#D1.3) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.3.ipynb) |
| [D1.4 路線巡查 · Route Inspection](D1.4.ipynb) | [焊縫巡查 · Weld Inspection](https://alevel-engineering-maths.xyh9979.com/#D1.4) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.4.ipynb) |
| [D1.5 旅行推銷員問題 · The Travelling Salesman Problem](D1.5.ipynb) | [鑽孔次序 · Drilling Order](https://alevel-engineering-maths.xyh9979.com/#D1.5) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.5.ipynb) |
| [D1.6 關鍵路徑分析 · Critical Path Analysis](D1.6.ipynb) | [專題工期 · Project Duration](https://alevel-engineering-maths.xyh9979.com/#D1.6) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.6.ipynb) |
| [D1.7 線性規劃 · Linear Programming](D1.7.ipynb) | [生產排程 · Production Planning](https://alevel-engineering-maths.xyh9979.com/#D1.7) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/D1.7.ipynb) |

## filter

循線車 · Line following

| 數學與程式 | 工程與科學 | 執行 |
|---|---|---|
| [S1.2 + 循線車的 24 毫米 · Moving Average Delay](filter_lab.ipynb) | [訊號處理 · Signal processing](https://alevel-engineering-maths.xyh9979.com/filter) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xiaoyh-code/alevel-engineering-maths-notebooks/blob/main/filter_lab.ipynb) |

各章附原書或教學頁面連結，PDF 頁碼按閱讀器顯示的頁序。書籍及參考資料由原作者或出版機構提供。
