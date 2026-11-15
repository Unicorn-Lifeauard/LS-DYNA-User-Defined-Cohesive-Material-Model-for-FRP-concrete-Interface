# LS-DYNA User-Defined Cohesive Material Model for FRP-concrete Interface

This repository provides a **user-defined cohesive material model subroutine** for LS-DYNA, including:

- Custom solver executable
- Material model implementation
- Usage instructions
- Example keyword (`.k`) files

---

## 1. Installation & Setup

### 1.1 Download Solver

Download the custom LS-DYNA solver (`ls971.exe`) from the **Releases** section of this repository.

> ⚠️ This solver includes the compiled user-defined material model. Use the solver, source code, and example files from the same release. A valid LS-DYNA license is required.

---

### 1.2 Install Solver

Place the solver executable into your LS-DYNA installation directory:

```text
D:\Program Files (x86)\lsdyna\program\
```

---

### 1.3 Configure Solver in LS-DYNA Manager

1. Open **LS-DYNA Manager**
2. Navigate to:

   ```text
   Solver → Select LS-DYNA Solver
   ```

3. Browse to the `program` directory
4. Select the custom solver `ls971.exe`

---

## 2. How to Use the Subroutine

### Step 1: Generate Keyword File

Create your model using a preprocessor and export a `.k` file.

---

### Step 2: Modify Element Formulation

In your keyword file, locate:

```text
*SECTION_SOLID
```

Set:

```text
ELFORM = 19
```

---

### Step 3: Define Material Model

Replace the material model with:

```text
*MAT_USER_DEFINED_MATERIAL_MODELS
```

Then define parameters according to Section 3 below.

---

### Step 4: Run Simulation

1. Load the `.k` file in LS-DYNA Manager
2. Click:

   ```text
   Solver → Start LS-DYNA Analysis
   ```

---

## 3. Material Parameter Definition

The user-defined material is specified using:

```text
*MAT_USER_DEFINED_MATERIAL_MODELS
```

This material definition contains **7 data cards**:

- Cards 1–2 → LS-DYNA standard
- Cards 3–7 → User-defined cohesive model

The title line added by the optional `_TITLE` suffix is not included in this count.

### Required settings

- `MT = 41`
- `LMC = 33`
- `NHV = 45`

---

### 🔹 Card 1

| MID | RO | MT | LMC | NHV |
|-----|----|----|-----|-----|

- `MID`: Material ID
- `RO`: Density (`g/mm³` for `ROFLG = 0`; `g/mm²` for `ROFLG = 1`)
- `MT`: Subroutine ID → **41**
- `LMC`: Number of material parameters → **33**
- `NHV`: Number of history variables → **45**

---

### 🔹 Card 2

| IVECT | IFAIL |
|-------|-------|

- `IVECT`: Set to **1** for the supplied vectorized cohesive subroutine
- `IFAIL`:
  - 0 → no element deletion
  - 1 → allow element deletion

---

### 🔹 Card 3

| ROFLG | INTFAIL | FCU | FT | RATE | BETA1 | PARA1_1 | PARA1_2 |
|-------|---------|-----|----|------|-------|---------|---------|

- `ROFLG`:
  - 0 → volume density
  - 1 → area density
- `INTFAIL`: Number of failed integration points required for element deletion (1–4); 0 disables deletion. The supplied three-point-bending examples use **4**
- `FCU`: Concrete cylinder compressive strength, f′c (MPa)
- `FT`: Tensile-strength input (MPa), auto-computed if 0; see Section 4
- `RATE`:
  - 1 → include strain-rate effects
  - 0 → ignore strain-rate effects
- `BETA1`: Width-effect factor (tangential direction 1), not the width ratio itself
- `PARA1_1`: Peak shear stress coefficient
- `PARA1_2`: Slip coefficient at peak stress

---

### 🔹 Card 4

| GIF1 | SOFT1 | SMAX1 | G1 | BETA2 | PARA2_1 | PARA2_2 | GIF2 |
|------|-------|-------|----|-------|---------|---------|------|

- `GIF1`: Fracture energy (tangential direction 1, N/mm)
- `SOFT1`: Softening start slip (mm)
- `SMAX1`: Maximum slip control (mm)
- `G1`: Unloading stiffness (MPa/mm); 0 selects the internally calculated value
- `BETA2`: Width-effect factor (tangential direction 2)
- `PARA2_1`, `PARA2_2`: Same as Card 3 but for direction 2
- `GIF2`: Fracture energy (tangential direction 2, N/mm)

---

### 🔹 Card 5

| SOFT2 | SMAX2 | G2 | LAM | GIF3 | G3 | G4 | MESH |
|-------|-------|----|-----|------|----|----|------|

- `SOFT2`, `SMAX2`: Softening controls (direction 2)
- `G2`: Unloading stiffness (MPa/mm); 0 selects the internally calculated value
- `LAM`: Displacement ratio (normal tension)
- `GIF3`: Mode-I post-peak energy parameter (N/mm), excluding the pre-peak elastic area
- `G3`: Unloading stiffness (tension, MPa/mm)
- `G4`: Unloading stiffness (compression, MPa/mm)
- `MESH`: Initial cohesive thickness used by the model (mm); use 0 only for the zero-thickness option

---

### 🔹 Card 6

| NCMAX | XMU | SCT | MTI | WIDTH | SR_S | SR_C | Mor |
|-------|-----|-----|-----|-------|------|------|-----|

- `NCMAX`: Maximum normal compression displacement (mm)
- `XMU`: Mixed-mode criterion: 0 → BK; ≥1 → power law with `XMU` as the exponent
- `SCT`: Tangential DIF formulation selector: 0 → slip-velocity-based option; 1 → the proposed strain-rate-based option. `RATE` controls activation
- `MTI`: Mixed-mode switch (0/1)
- `WIDTH`: Local cohesive element width used in the rate calculation (mm), not the specimen width
- `SR_S`: Reference shear strain rate (`ms⁻¹`); 0 uses the default `10⁻⁸ ms⁻¹` (= `10⁻⁵ s⁻¹`)
- `SR_C`: Critical normal tensile strain rate (`s⁻¹`); 0 selects automatic calculation
- `Mor`: Friction angle (degrees) for the optional compression–shear modification; 0 disables this modification

---

### 🔹 Card 7

| User_SR |
|---------|

- `User_SR`: Specified tangential strain rate (`ms⁻¹`), 0 = automatic. This is not an override of the normal strain rate

---

## 4. Additional Notes

- The implementation uses **mm–ms–g–N–MPa** units. Convert rates accordingly; for example, `20 mm/s = 0.02 mm/ms`.
- Parameter values must follow the definitions above. Some zero values select automatic calculation, a default value, or an inactive option.
- For **zero-thickness** cohesive elements:

  ```text
  ROFLG = 1
  MESH = 0
  ```

  Use area density in this case. For finite-thickness cohesive elements, specify the model's initial thickness in `MESH` and choose the density consistently with `ROFLG`. The supplied finite-thickness examples use `ROFLG = 0`. Normal strain-rate enhancement is not applied when `MESH = 0`.
- If `FT = 0`, the current implementation calculates:

  ```text
  Normal tensile strength:
    ft,n = 0.3 × FCU^(2/3)                 for FCU ≤ 50 MPa
    ft,n = 2.12 × ln[1 + 0.1 × (FCU + 8)] for FCU > 50 MPa
  Shear-strength reference:
    ft,s = 0.46 × FCU^0.55
  ```

  A positive `FT` overrides both strength references.
- `RATE = 1` enables this cohesive material's strain-rate effects. Rate effects in other materials, including K&C concrete, are controlled separately.
- `G1`, `G2 = 0` select internally calculated unloading stiffnesses; they do **not** disable damage.
- `MTI = 1` enables mixed-mode behaviour.
- For the proposed exponential shear-softening law, keep `SOFT1 = SMAX1 = SOFT2 = SMAX2 = 0`.

---
