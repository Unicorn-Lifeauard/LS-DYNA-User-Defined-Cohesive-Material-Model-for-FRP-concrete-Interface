#  LS-DYNA User-Defined Cohesive Material Model for FRP-concrete Interface

This repository provides a **user-defined cohesive material model subroutine** for LS-DYNA, including:

- Custom solver executable  
- Material model implementation  
- Usage instructions  
- Example keyword (`.k`) files  

---

##  1. Installation & Setup

### 1.1 Download Solver

Download the custom LS-DYNA solver (`ls971.exe`) from the **Releases** section of this repository.

> ⚠️ This solver includes the compiled user-defined material model.

---

### 1.2 Install Solver

Place the solver executable into your LS-DYNA installation directory:

```
D:\Program Files (x86)\lsdyna\program\
```

---

### 1.3 Configure Solver in LS-DYNA Manager

1. Open **LS-DYNA Manager**
2. Navigate to:
   ```
   Solver → Select LS-DYNA Solver
   ```
3. Browse to the `program` directory
4. Select the custom solver `ls971.exe`

---

##  2. How to Use the Subroutine

### Step 1: Generate Keyword File

Create your model using a preprocessor and export a `.k` file.

---

### Step 2: Modify Element Formulation

In your keyword file, locate:

```
*SECTION_COHESIVE
```

Set:

```
ELFORM = 19
```

---

### Step 3: Define Material Model

Replace the material model with:

```
*MAT_USER_DEFINED_MATERIAL_MODELS
```

Then define parameters according to Section 3 below.

---

### Step 4: Run Simulation

1. Load the `.k` file in LS-DYNA Manager  
2. Click:
   ```
   Solver → Start LS-DYNA Analysis
   ```

---

##  3. Material Parameter Definition

The user-defined material is specified using:

```
*MAT_USER_DEFINED_MATERIAL_MODELS
```

This material definition contains **7 cards**:

- Cards 1–2 → LS-DYNA standard  
- Cards 3–7 → User-defined cohesive model  

### Required settings

- `MT = 41`
- `LMC = 33`
- `NHV = 11`

---

### 🔹 Card 1

| MID | RO | MT | LMC | NHV |
|-----|----|----|-----|-----|

- `MID`: Material ID  
- `RO`: Density (`g/mm³` or `g/mm²` for zero-thickness elements)  
- `MT`: Subroutine ID → **41**  
- `LMC`: Number of material parameters → **33**  
- `NHV`: Number of history variables → **11**  

---

### 🔹 Card 2

| IVECT | IFAIL |
|-------|--------|

- `IVECT`:  
  - 1 → vectorized (recommended)  
  - 0 → scalar  
- `IFAIL`:  
  - 0 → no failure  
  - 1 → allow element failure  

---

### 🔹 Card 3

| ROFLG | INTFAIL | FCU | FT | RATE | BETA1 | PARA1_1 | PARA1_2 |
|-------|---------|-----|----|------|-------|---------|---------|

- `ROFLG`:  
  - 0 → volume density  
  - 1 → area density (cohesive elements)  
- `INTFAIL`: element deletion criterion (0–4, recommend 1)  
- `FCU`: concrete compressive strength (MPa)  
- `FT`: tensile strength (MPa), auto-computed if 0  
- `RATE`:  
  - 1 → include strain-rate effects  
  - 0 → ignore  
- `BETA1`: width ratio (tangential direction 1)  
- `PARA1_1`: peak shear stress coefficient  
- `PARA1_2`: slip coefficient at peak stress  

---

### 🔹 Card 4

| GIF1 | SOFT1 | SMAX1 | G1 | BETA2 | PARA2_1 | PARA2_2 | GIF2 |
|------|-------|-------|----|-------|---------|---------|------|

- `GIF1`: fracture energy (Mode II, tangential 1)  
- `SOFT1`: softening start slip (mm)  
- `SMAX1`: maximum slip (mm)  
- `G1`: unloading stiffness (MPa/mm)  
- `BETA2`: width ratio (tangential direction 2)  
- `PARA2_1`, `PARA2_2`: same as Card 3 but for direction 2  
- `GIF2`: fracture energy (Mode II, tangential 2)  

---

### 🔹 Card 5

| SOFT2 | SMAX2 | G2 | LAM | GIF3 | G3 | G4 | MESH |
|-------|-------|----|-----|------|----|----|------|

- `SOFT2`, `SMAX2`: softening parameters (direction 2)  
- `G2`: unloading stiffness (MPa/mm)  
- `LAM`: displacement ratio (normal tension)  
- `GIF3`: fracture energy (Mode I)  
- `G3`: unloading stiffness (tension)  
- `G4`: unloading stiffness (compression)  
- `MESH`: initial thickness (mm), use 0 for cohesive  

---

### 🔹 Card 6

| NCMAX | XMU | SCT | MTI | WIDTH | SR_S | SR_C | Mor |
|-------|-----|-----|-----|-------|------|------|-----|

- `NCMAX`: max normal compression displacement (mm)  
- `XMU`: mixed-mode exponent (1.0–2.0)  
- `SCT`: tangential DIF switch (0/1)  
- `MTI`: mixed-mode switch (0/1)  
- `WIDTH`: element width (mm)  
- `SR_S`: shear strain rate (s⁻¹)  
- `SR_C`: critical strain rate  
- `Mor`: friction angle (30°–60° recommended)  

---

### 🔹 Card 7

| User_SR |
|---------|

- `User_SR`: user-defined strain rate (s⁻¹), 0 = auto  

---

##  4. Additional Notes

- All parameters should be **positive values**
- For cohesive elements:
  ```
  ROFLG = 1
  MESH = 0
  ```
- If `FT = 0`:
  ```
  ft = 0.395 * (fcu)^0.55
  ```
- `RATE = 1` enables strain-rate effects  
- `G1`, `G2 = 0` → no plastic damage  
- `MTI = 1` → enable mixed-mode behavior  

---

##  5. Repository Structure

```
├── solver/
│   └── ls971.exe
├── src/
│   └── user_material.f
├── examples/
│   └── demo_case.k
├── docs/
│   └── theory.pdf
└── README.md
```

---

