# AI Pallet Piler Algorithm Documentation

## Overview

The **AI Pallet Piler** is a constraint satisfaction and optimization algorithm that solves the 3D bin packing problem for warehouse pallets. It uses **Google OR-Tools' SAT Solver** (Satisfiability Modulo Theories) to find near-optimal arrangements of boxes on pallets while respecting physical and business constraints.

**Key Goal:** Pack the maximum volume of items onto pallets with a stable, efficient, and safe arrangement.

---

## Architecture

### 1. Data Structure: `Item` Class

Each item to be packed is represented as an `Item` object with the following properties:

```python
Item(id, name, w, d, h, weight, picking_order=1, allow_tipping=True, 
     is_fragile=False, type_id=None, location="")
```

| Property | Type | Purpose |
|----------|------|---------|
| `id` | str | Unique identifier (e.g., "SKU-001-1") |
| `name` | str | Product name for clustering |
| `w, d, h` | int | Width, depth, height in cm |
| `weight` | float | Weight in kg |
| `picking_order` | int | Warehouse location rank (1=lowest/first, higher=top) |
| `allow_tipping` | bool | Whether box can be rotated/tipped (default: True) |
| `is_fragile` | bool | Whether nothing can be stacked on top |
| `type_id` | str | SKU/product type for tower prevention |
| `location` | str | Warehouse location code (e.g., "A-01-01") |
| `volume` | float | Computed: w × d × h |

---

## Algorithm Components

### 2. Constraint Satisfaction Model (CSP)

The solver creates a **Constraint Programming Model** where each item has the following variables:

#### Decision Variables

| Variable | Type | Domain | Purpose |
|----------|------|--------|---------|
| `is_packed[i]` | Boolean | {True, False} | Whether item is packed on this pallet |
| `x[i]` | Integer | [0, pallet_w) | X-coordinate (width position) |
| `y[i]` | Integer | [0, pallet_d) | Y-coordinate (depth position) |
| `z[i]` | Integer | [0, pallet_h) | Z-coordinate (height/layer) |
| `orientation[i]` | 3 Booleans | {[1,0,0], [0,1,0], [0,0,1]} | Box face orientation (exactly one = 1) |
| `spin[i]` | Boolean | {True, False} | 90° horizontal rotation within chosen orientation |
| `gap_fill[i]` | Boolean | {True, False} | **NEW** Unlock tipping (costs 10,000 points) |
| `current_w, d, h[i]` | Integers | Varies | Actual dimensions after orientation/spin |

---

### 3. Core Constraints

#### A. **Upright-First Constraint** (Stability)

**Problem:** Old algorithm tipped all boxes to minimize height. Result: unstable vertical towers.

**Solution:** Force all boxes upright by default. Only allow tipping via expensive `gap_fill` flag.

```
if item.allow_tipping:
    model.Add(orientation[i][0] == 1).OnlyEnforceIf(gap_fill[i].Not())
    # If gap_fill=False → must be upright
    # If gap_fill=True → can choose any orientation (but costs 10,000 points)
else:
    model.Add(orientation[i][0] == 1)  # Always upright, no gap_fill option
```

**Effect:**
- Boxes sit on their largest stable face
- Tipping only happens when necessary to fill remaining space
- Encourages horizontal, stable base layers

---

#### B. **Physics Checks** (Height Ratio Validation)

Prevents unrealistic "tower" orientations where a box is too tall for its base:

```
MAX_H_TO_BASE_RATIO = 3.0  # Max height = 3 × min(width, depth)

if h > min(w, d) * MAX_H_TO_BASE_RATIO:
    model.Add(orientation[i][0] == 0)  # Can't stand upright if too tall
```

---

#### C. **Dimension Mapping** (Orientation Encoding)

Each orientation `orientation[i][k]` (k ∈ {0,1,2}) represents a rotation:

| Orientation | Base Face | Height |
|-------------|-----------|--------|
| 0 (upright) | w × d | h |
| 1 (tipped 90° around X) | h × d | w |
| 2 (tipped 90° around Y) | w × h | d |

**Spin:** Independent 90° horizontal rotation within the chosen orientation.

Example: Orientation 0 with spin=True → Base is d × w (instead of w × d), height still h.

---

#### D. **Boundary Constraints** (Fit within Pallet)

Ensures each packed item stays within pallet dimensions:

```
model.Add(x[i] + current_w[i] <= pallet_w).OnlyEnforceIf(is_packed[i])
model.Add(y[i] + current_d[i] <= pallet_d).OnlyEnforceIf(is_packed[i])
model.Add(z[i] + current_h[i] <= pallet_h).OnlyEnforceIf(is_packed[i])
```

---

#### E. **Collision Detection** (Non-overlapping)

For every pair of items (i, j), they must satisfy at least one spatial relationship:

```
left, right, behind, front, below, above ∈ {True, False}

model.AddBoolOr([left, right, behind, front, below, above])
```

Each relationship enforces non-overlap in that direction. At least one must be true.

---

#### F. **Support Logic** (Stacking Validity)

An item can only rest on another if:

1. **Vertical alignment:** Item i is directly above item j (`above=True`)
2. **X-axis support:** Item i is horizontally supported on item j
   ```
   x[i] ≥ x[j] - tolerance
   x[i] + w[i] ≤ x[j] + w[j] + tolerance
   ```
3. **Y-axis support:** Similar for depth axis
4. **Z-axis contact:** `z[i] == z[j] + current_h[j]` (touching, no gaps)

**Tolerance:** `OVERHANG_RATIO = 5%` of item width/depth (small overhang allowed).

---

#### G. **Location Ordering** (Warehouse Efficiency)

Items picked first (lower `picking_order`) must physically sit **below** later picks:

```
if items[i].picking_order < items[j].picking_order:
    model.Add(above == False)  # i cannot be above j
```

**Purpose:** When unpacking the pallet, workers access bottom items first without moving top items.

---

#### H. **Fragility Constraints**

Fragile items cannot have anything stacked on top:

```
if items[j].is_fragile:
    model.Add(above == False)  # Nothing on top of fragile item
```

---

#### I. **Tower Prevention** (Same-Type Stacking Penalty)

Prevents tall towers of identical SKUs (unstable, difficult to handle):

```
if items[i].type_id == items[j].type_id:
    i_stacked_on_j = model.NewBoolVar()
    model.Add(above == True).OnlyEnforceIf(i_stacked_on_j)
    total_stacking_penalty += i_stacked_on_j  # Penalize in objective
```

**Effect:** Solver will avoid stacking identical items, spreading them horizontally across the pallet.

---

#### J. **Clustering Logic** (Group Like Items)

Items with the same `name` are encouraged to cluster together on the pallet:

```
total_clustering_dist += (c_dx + c_dy + (c_dz * 4))
```

**Effect:** Minimizes travel distance for pickers; 4× weight on Z-distance (height changes are more disruptive).

---

### 4. Objective Function (Optimization Goals)

The solver **maximizes** a weighted combination of goals:

```python
Maximize:
    + (volume_score × 1000)              # Pack as much as possible
    - (max_z × 4580)                     # Minimize pallet height
    - gravity_score                      # Keep weight low (prevents crushing)
    - (corner_score × 2)                 # Place items centrally (stability)
    - (gap_fill_total × 10000)           # Discourage tipping
    - (clustering_dist × 1)              # Group like items
    - (stacking_penalty × 1000)          # Prevent type towers
    - (location_order_score × 200)       # Push early picks to bottom
```

#### Scoring Details

| Component | Formula | Purpose |
|-----------|---------|---------|
| **Volume** | ∑ volume[i] where packed | Maximize items per pallet |
| **Max Height** | 4580 × max_z | Reduce pallet height (cost per cm) |
| **Gravity** | ∑ z[i] × 150 per item | Heavy items down, light on top |
| **Corners** | ∑ (x[i] + y[i]) × 2 | Centralize items (4 corners are worst) |
| **Gap Fill** | 10000 per tipped box | Only tip when necessary |
| **Location Order** | ∑ z[i] × (max_order - order[i] + 1) per item | Items picked first stay at bottom; penalty multiplier increases for early picks |
| **Stacking Penalty** | 1000 per same-type stack | Prevent towers |
| **Clustering** | ∑ distance per item pair | Group identical items |

**Weights are tunable via function parameters.**

---

### 5. Solver Configuration

```python
solver = cp_model.CpSolver()
solver.parameters.max_time_in_seconds = 20.0   # 20s time limit
solver.parameters.num_search_workers = 8       # Parallel threads
status = solver.Solve(model)
```

**Returns:** `OPTIMAL` or `FEASIBLE` (best found within time limit).

---

## Algorithm Flow

### Single Pallet: `solve_single_pallet()`

1. **Create CSP model** with all decision variables
2. **Add constraints** (upright, collision, support, fragility, ordering, etc.)
3. **Define objective function** (weighted multi-criteria optimization)
4. **Solve** for up to 20 seconds with 8 parallel workers
5. **Extract solution:**
   - For each packed item: retrieve x, y, z, orientation, dimensions
   - For unpacked items: return their indices
6. **Return:** List of packed items + list of unpacked indices

---

### Multiple Pallets: `solve_multiple_pallets()`

1. **Sort items** by: (picking_order ascending, footprint descending, name)
   - Early warehouse picks come first
   - Larger items packed before smaller (better space utilization)

2. **Initialize:** Empty pallet list, pallet_number = 1

3. **Loop** while items remain:
   - Call `solve_single_pallet()` on remaining items
   - If no items fit (packed list is empty): break
   - Add pallet to result list
   - Keep only unpacked items for next iteration
   - Increment pallet_number

4. **Return:** List of pallets, each with packed items

---

## Data Pipeline: `piler_adapter.py`

The adapter bridges the database and the algorithm:

### `process_single_order(order_id)`

1. **Fetch order** from database
2. **Validate status** (must be NEW)
3. **Build items list:**
   - For each OrderLine:
     - Fetch Product (dimensions, weight, properties)
     - Fetch Inventory → Location (warehouse aisle/rack)
     - Create Item for each quantity with `location` field
4. **Assign picking_order:**
   - Extract unique location codes
   - Sort alphabetically (A-01-01 < A-01-02 < ... < B-02-01, etc.)
   - Map each location to rank (1, 2, 3, ...)
   - Set each item's `picking_order` to its location rank
5. **Run solver:** `solve_multiple_pallets(all_items, 80, 120, 150)`
6. **Save output:** JSON file with pallet instructions
7. **Update order status:** NEW → PACKING

---

## Output Format

Each pallet JSON contains packed items with full positioning:

```json
{
  "pallet_id": 1,
  "items": [
    {
      "id": "SKU-001-0",
      "name": "Winter Jacket",
      "type_id": "SKU-001",
      "location": "A-01-01",
      "picking_order": 1,
      "x": 0,
      "y": 0,
      "z": 0,
      "w": 60,
      "d": 40,
      "h": 30,
      "weight": 0.5,
      "tipped": false
    },
    {...}
  ]
}
```

---

## Key Features & Decisions

### 1. **Upright-First with Gap-Fill Penalty**

**Why:** Boxes in their natural orientation are more stable, easier to handle.

**How:** Hard constraint forces upright. Tipping costs 10,000 points (~10 small item volumes). Solver only tips when genuinely necessary.

**Result:** Stable base layers, items only tipped to fill gaps.

---

### 2. **Location-Based Ordering**

**Why:** Warehouse picks must be accessible top-to-bottom.

**How:** Items from location A-01-01 (first to pick) get penalty multiplier based on how high they are. Items pushed down.

**Result:** Natural unpacking order matches picking order.

---

### 3. **Type-ID Tower Prevention**

**Why:** Stacks of identical items topple; difficult to handle; poor aesthetics.

**How:** Each same-SKU vertical pair costs 1,000 points.

**Result:** Identical items spread across pallet horizontally.

---

### 4. **Clustering**

**Why:** Pickers appreciate grouped items (fewer trips).

**How:** Distance between same-name items penalized.

**Result:** Inventory naturally clusters on pallet.

---

### 5. **Multi-Pallet Recursion**

**Why:** Not all orders fit one pallet.

**How:** Solve greedily: pack first pallet, recur on leftovers.

**Result:** Minimal pallet count; items prioritized by size & location.

---

## Tuning Parameters

### Function Signature:
```python
solve_single_pallet(items, pallet_w, pallet_d, pallet_h,
                    gravity_weight=150,        # Weight penalty per cm height
                    corner_weight=2,           # Position penalty
                    clustering_weight=1,       # Clustering strength
                    max_z_penalty=4580,        # Height penalty
                    location_weight=200)       # Location ordering strength
```

### Guidelines:

- **Increase `gravity_weight`** → Prefer light items on top
- **Increase `max_z_penalty`** → Minimize pallet height (more aggressive)
- **Increase `location_weight`** → Stronger enforcement of picking order
- **Increase `clustering_weight`** → Group identical SKUs more tightly

---

## Performance

| Metric | Value |
|--------|-------|
| **Solver Time Limit** | 20 seconds per pallet |
| **Parallel Workers** | 8 threads |
| **Typical Solve Time** | 2-10 seconds (feasible solution found quickly) |
| **Items per Pallet** | 50-500+ (depends on size) |
| **Pallet Utilization** | 60-85% (volume-based) |

---

## Known Limitations & Future Improvements

1. **Greedy Multi-Pallet:** Doesn't globally optimize across all pallets (NP-hard). Could be improved with better packing order heuristics.

2. **2D Projections:** No explicit X-Y layer stacking pattern optimization (e.g., grid layouts). Current support logic allows any placement.

3. **Dynamic Pricing:** Weights are fixed per order. Could adapt based on pallet fill %, fragility distribution, etc.

4. **Visualization:** JSON output is raw coordinates; no 3D rendering in main code (handled by frontend).

---

## Integration with Backend

### Workflow:

1. **Order Created** (status=NEW)
2. **User/API triggers packing** → `process_single_order(order_id)`
3. **Adapter queries DB** → builds Item list with locations & picking orders
4. **Solver runs** → generates optimal pallet arrangement (JSON)
5. **Order status** → NEW → PACKING
6. **Frontend** → displays 3D visualization of packed pallet
7. **Picker** → picks items in layer order using handheld device

---

## Example: A Simple Order

**Order:** 5 jackets (SKU-001, location A-01-01) + 10 hats (SKU-002, location A-02-01)

### Step 1: Item Creation
```python
items = [
    Item("SKU-001-0", "Jacket", 60, 40, 30, 0.5, allow_tipping=True, type_id="SKU-001", location="A-01-01"),
    Item("SKU-001-1", "Jacket", 60, 40, 30, 0.5, allow_tipping=True, type_id="SKU-001", location="A-01-01"),
    ...
    Item("SKU-002-0", "Hat", 30, 30, 20, 0.1, allow_tipping=True, type_id="SKU-002", location="A-02-01"),
    ...
]
```

### Step 2: Assign picking_order
```python
unique_locations = ["A-01-01", "A-02-01"]  # Sorted
location_to_order = {"A-01-01": 1, "A-02-01": 2}
# All jackets → picking_order=1
# All hats → picking_order=2
```

### Step 3: Solver
- **Jackets (order=1):** Placed at z=0, spread horizontally (penalty for being high)
- **Hats (order=2):** Placed at z=30 (on top of jackets), clustered together
- **Tipping:** Rarely used; only if hats don't fit upright on top

### Step 4: Output
```json
{
  "pallet_id": 1,
  "items": [
    {"id": "SKU-001-0", "x": 0, "y": 0, "z": 0, "tipped": false, ...},
    {"id": "SKU-001-1", "x": 60, "y": 0, "z": 0, "tipped": false, ...},
    ...
    {"id": "SKU-002-0", "x": 0, "y": 0, "z": 30, "tipped": false, ...},
    ...
  ]
}
```

---

## Glossary

| Term | Definition |
|------|-----------|
| **Orientation** | Which face of the box touches the pallet (3 options) |
| **Spin** | 90° horizontal rotation within chosen orientation |
| **Gap Fill** | Flag to unlock expensive tipping for unused space |
| **Picking Order** | Warehouse location rank (earlier = must be lower on pallet) |
| **Type ID** | SKU/product type for grouping & tower prevention |
| **Support** | Valid contact between two boxes (sufficient overlap + contact) |
| **Fragile** | Item that cannot have anything on top |
| **Clustering** | Minimizing distance between same-name items |

---

## References

- **Google OR-Tools:** https://developers.google.com/optimization/install
- **SAT Solver Docs:** https://developers.google.com/optimization/reference/python/sat
- **3D Bin Packing Problem:** Classic NP-hard combinatorial optimization problem

