---
aside: false
---

# Inside the knee

A single slice shows one cross-section of the joint. Volume rendering combines the slices into a view of how the bones fit together.

![A VTK volume rendering of the knee with dense structures highlighted in warm ivory.](/showcase/knee.webp)

This rendering uses the Visible Woman knee volume. A transfer function assigns color and opacity to scan intensities. Lower intensities contribute little to the image, while higher intensities bring the bone into view.

[View the source dataset](https://github.com/pyvista/data/blob/master/Data/vw_knee.slc) · [Explore a Python volume-rendering example](https://examples.vtk.org/site/Python/VolumeRendering/SimpleRayCast/)
