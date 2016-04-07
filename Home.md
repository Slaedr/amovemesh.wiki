Welcome to the AMoCurve wiki!

Things to do
------------
The following are relateively smaller things to do.
- Create a wiki
- Write 3D hybrid mesh class
- Remove old classes such as UTriMeshCurved etc
- Test the 3D Delaunay triangulation more extensively
- Use the templated array class from amatrixt.hpp in all downstream code - this will improve performance.
- Make ndim a template parameter to the mesh classes - this will result in performance gains through loop-unrolling, hopefully.
- Use YAML-cpp (or something similar) for processing control files
- In the mesh classes, extend compute_topological() to high-order elements

Roadmap
-------
- Speed up the 3D Delaunay triangulation implemenation by using more efficient data structures and by bin-sorting the points. Though this is not currently central to curved mesh generation, it is necessary for 3D Delaunay-graph-based mesh movement methods.
- Wrap up the implementation of face-centered WALF reconstruction for smooth surfaces; make sure it runs for meshes with multiple surfaces (2sphere.msh, for example).
- Implement a simple feature-detection algorithm by comparing normals across faces to identify ridges.