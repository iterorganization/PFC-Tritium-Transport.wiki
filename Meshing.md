## Quick Overview

The `mesh.py` file in your input folder must define a `BINS_MESHES` dictionary that maps bin IDs to mesh objects.

---

## Basic Structure

```python
from hisp.mesh import Mesh

BINS_MESHES = {
    1: Mesh(x_n=1000, start=0, stop=0.005),
    2: Mesh(x_n=1000, start=0, stop=0.005),
    3: Mesh(x_n=1500, start=0, stop=0.005),  # Different resolution
    # ... one entry per bin
}
```

- **x_n**: Number of mesh points
- **start**: Domain start (usually 0)
- **stop**: Domain end (usually the thickness in meters)

---

## Using Mesh Vertex Functions

### Example 1: Uniform Mesh (Default)
```python
from hisp.mesh import Mesh

BINS_MESHES = {
    1: Mesh(x_n=1000, start=0, stop=0.005),
}
```

### Example 2: Graded Mesh
Use `graded_vertices` to concentrate mesh points near the surface (where concentration gradients are steep):

```python
from hisp.mesh import Mesh, graded_vertices

BINS_MESHES = {
    1: Mesh(vertices=graded_vertices(start=0, stop=0.005, n=1000, r=1.05)),
}
```

- **r**: Grading ratio (>1 concentrates points at start, <1 at end)
- **r=1.05** gives moderate grading
- **r=1.1** gives strong grading

---

## Custom Vertex Functions

You can create your own vertex distribution functions or apply conditional logic:

### Example 3: Custom Vertex Function
```python
from hisp.mesh import Mesh
import numpy as np

def my_vertex_distribution(start, stop, n):
    """Create vertices with custom distribution."""
    return np.linspace(start, stop, n)**2  # Quadratic spacing

BINS_MESHES = {
    1: Mesh(vertices=my_vertex_distribution(0, 0.005, 1000)),
}
```

### Example 4: Material-Based Conditioning
```python
from hisp.mesh import Mesh, graded_vertices

def get_mesh_for_bin(bin_obj):
    """Return mesh based on material type."""
    if bin_obj.material.name == "W":
        # Finer mesh for tungsten
        return Mesh(vertices=graded_vertices(0, bin_obj.thickness, n=1500, r=1.1))
    elif bin_obj.material.name == "Cu":
        # Coarser mesh for copper
        return Mesh(x_n=800, start=0, stop=bin_obj.thickness)
    else:
        # Default
        return Mesh(x_n=1000, start=0, stop=bin_obj.thickness)

# Build dictionary from input table
from bins_from_csv.csv_bin_loader import CSVBinLoader

loader = CSVBinLoader("input_table.csv")
csv_reactor = loader.load_reactor()

BINS_MESHES = {bin.bin_id: get_mesh_for_bin(bin) for bin in csv_reactor.bins}
```

### Example 5: Thickness-Based Conditioning
```python
from hisp.mesh import Mesh

def get_mesh_for_bin(bin_obj):
    """Return mesh resolution based on thickness."""
    thickness = bin_obj.thickness
    
    if thickness < 0.001:  # < 1 mm
        n = 500
    elif thickness < 0.01:  # < 10 mm
        n = 1000
    else:  # >= 10 mm
        n = 2000
    
    return Mesh(x_n=n, start=0, stop=thickness)

# Build dictionary (same as example 4)
...
```

### Example 6: Mode-Based Conditioning
```python
from hisp.mesh import Mesh, graded_vertices

def get_mesh_for_bin(bin_obj):
    """Return mesh based on bin mode (plasma exposure level)."""
    if bin_obj.mode in ["highwetted", "lowwetted", "wetted"]:
        # Higher exposure → finer mesh near surface
        return Mesh(vertices=graded_vertices(0, bin_obj.thickness, n=1200, r=1.1))
    elif bin_obj.mode == "shadowed":
        # Lower exposure → coarser mesh
        return Mesh(x_n=800, start=0, stop=bin_obj.thickness)
    else:
        # Default
        return Mesh(x_n=1000, start=0, stop=bin_obj.thickness)

# Build dictionary (same as example 4)
...
```

---

## Full Example with All Bins

```python
from hisp.mesh import Mesh, graded_vertices
from bins_from_csv.csv_bin_loader import CSVBinLoader

def get_mesh_for_bin(bin_obj):
    """Adaptive mesh based on material, thickness, and mode."""
    
    # Base resolution from material
    if bin_obj.material.name == "W":
        base_n = 1000
        grading_r = 1.1
    elif bin_obj.material.name == "Cu":
        base_n = 800
        grading_r = 1.0  # No grading
    else:
        base_n = 1000
        grading_r = 1.05
    
    # Adjust for thickness
    thickness_factor = max(0.5, min(2.0, bin_obj.thickness / 0.005))
    n = int(base_n * thickness_factor)
    
    # Add extra refinement for high-exposure bins
    if bin_obj.mode in ["highwetted", "wetted"]:
        n = int(n * 1.2)
    
    # Create mesh
    if grading_r > 1.0:
        return Mesh(vertices=graded_vertices(0, bin_obj.thickness, n, grading_r))
    else:
        return Mesh(x_n=n, start=0, stop=bin_obj.thickness)

# Load bins from CSV
loader = CSVBinLoader("input_table.csv")
csv_reactor = loader.load_reactor()

# Create mesh dictionary
BINS_MESHES = {bin.bin_id: get_mesh_for_bin(bin) for bin in csv_reactor.bins}
```

---