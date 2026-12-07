---
aside: false
---

# Stress around a notch

Where does a loaded plate carry the most stress? Two opposing notches narrow the plate in the middle. The simulation shows how strongly that change in shape concentrates stress.

![A finite-element plate with a band of warmer colors between its two notches.](/showcase/notch.webp)

Color shows the first normal-stress component from the finite-element solution, with warm colors marking higher values. VTK extracts the surface of the volume mesh and interpolates the nodal values across its faces. A faint mesh overlay shows where the solution was sampled.

[View the source dataset](https://github.com/pyvista/data/blob/master/Data/notch_stress_fixed.vtk) · [Explore surface extraction in VTK](https://vtk.org/doc/nightly/html/classvtkDataSetSurfaceFilter.html)
