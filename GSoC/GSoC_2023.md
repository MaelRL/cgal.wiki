<!--TOC-->

# Table of Contents
* [GSoC 2023 Projects](#gsoc-2023-projects)
  * [Point Sampling of Triangle Meshes with Poisson Disc Sampling](#point-sampling-of-triangle-meshes-with-poisson-disc-sampling)
  * [Geodesic Distance Computation Improvements](#geodesic-distance-computation-improvements)
  * [Constraint-based Point Set Denoising](#constraint-based-point-set-denoising)
  * [Approximated (Discrete) Centroidal Voronoi Diagrams](#approximated-discrete-centroidal-voronoi-diagrams)
  * [Enhancing the 2D Regularized Boolean Operation Demo](#enhancing-the-2d-regularized-boolean-operation-demo)
  * [Demonstrating 2D Arrangements Embedded on the Sphere](#demonstrating-2d-arrangements-embedded-on-the-sphere)
  * [Intrinsic Delaunay Triangulations](#intrinsic-delaunay-triangulations)
  * [Octree-based (Screened) Poisson Reconstruction](#octree-based-screened-poisson-reconstruction)
  * [Upgrading the 3D Demo to Qt6](#upgrading-the-3d-demo-to-qt6)
  * [Clustering 3D point clouds](#clustering-3d-point-clouds)
  * [Add Curvature Adaptative Remeshing](#add-curvature-adaptative-remeshing)
  * [Non-rigid Iterative Closest Point](#non-rigid-iterative-closest-point)
  * [CGAL Python Bindings: type annotations and examples](#cgal-python-bindings-type-annotations-and-examples)
* [Information Candidates Should Supply](#information-candidates-should-supply)
* [Previous Project Ideas and Successful Projects](#previous-project-ideas-and-successful-projects)

<!--TOC-->

The CGAL Project is a mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2023.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
**GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it**. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2023 Projects
### Point Sampling of Triangle Meshes with Poisson Disc Sampling
**Mentor**: Sébastien Loriot

**Project description:**
For various applications, a good sampling of triangle meshes is required. While CGAL provides different sampling strategies
in the [Polygon Mesh Processing package](https://doc.cgal.org/latest/Polygon_mesh_processing/), blue noise sampling is a
sampling strategy providing a uniform distribution, especially interesting if coupled with geodesic properties.
In this context, we propose to add to CGAL an implementation of the classical poisson disk sampling on
a triangle mesh. A warm up exercise could be to implementing such a function on a 2D and 3D triangle.
Various resources are provided below.

Resources:
* [CGAL mesh sampling function](https://doc.cgal.org/latest/Polygon_mesh_processing/group__PMP__distance__grp.html#ga6307a4504382c46dc3b0e578ca1f7a3b)
* [CGAL triangle sampling method](https://doc.cgal.org/latest/Generator/classCGAL_1_1Random__points__in__triangle__3.html)
* https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf
* https://www.researchgate.net/publication/221792549_Efficient_and_Flexible_Sampling_with_Blue_Noise_Properties_of_Triangular_Meshes
* http://extremelearning.com.au/an-improved-version-of-bridsons-algorithm-n-for-poisson-disc-sampling/
* http://extremelearning.com.au/evenly-distributing-points-in-a-triangle/
* https://pharr.org/matt/blog/2019/02/27/triangle-sampling-1
* http://archive.ymsc.tsinghua.edu.cn/pacm_download/38/276-2015_JCST_BNSurvey.pdf


**Required Skills:** C++14, Geometry Processing, Mesh Processing

**Contact:** sebastien.loriot@cgal.org

**Duration:** 175h

### Geodesic Distance Computation Improvements
**Mentor**: Mael Rouxel-Labbé

**Project description:**
There exists within CGAL multiple tools to compute geodesic distances over a mesh such as the [Heat Method](https://doc.cgal.org/latest/Heat_method_3/index.html#Chapter_HeatMethod) and the [Triangulated Mesh Shortest Path](https://doc.cgal.org/latest/Surface_mesh_shortest_path/index.html#Chapter_Surface_mesh_shortest_path) packages. There also exists a prototype implementation of the paper [Practical anisotropic geodesy](https://onlinelibrary.wiley.com/doi/abs/10.1111/cgf.12173). The goal of this project is to investigate a new method proposed by Trettner. et al, [Geodesic Distance Computation via Virtual Source Propagation](https://onlinelibrary.wiley.com/doi/full/10.1111/cgf.14371), implement it and compare it to our existing methods in terms of speed and robustness.

**Required Skills:** Geometry Processing, C++14

**Contact:** mael.rouxel.labbe@geometryfactory.com

**Duration:** 175h

### Constraint-based Point Set Denoising
**Mentor**: Martin Skrodzki and Sven Oesau

**Project description:**
An important part of the geometry processing pipeline consists of cleaning an input geometry.
This input geometry usually comes in the form of a 3D point cloud, but also bears noise, i.e., the points have an offset from the surface from which they were acquired.
While CGAL does provide [two smoothing strategies](https://doc.cgal.org/latest/Point_set_processing_3/index.html#Point_set_processing_3Smoothing) as part of the [Point Set processing package](https://doc.cgal.org/latest/Point_set_processing_3/index.html), these are not necessarily designed to denoise geometries with sharp features.
In this context, we propose to add to CGAL an implementation of [constraint-based point set denoising](https://www.sciencedirect.com/science/article/pii/S0097849318300797).
A possible extension of the project would be to also implement [the corresponding mesh denoising version](https://ieeexplore.ieee.org/document/8012522/authors).

**Resources:**
* [CGAL Point Set processing package](https://doc.cgal.org/latest/Point_set_processing_3/index.html)
* [CGAL Tutorial on Surface Reconstruction from Point Clouds (including outlier detection and smoothing)](https://doc.cgal.org/latest/Manual/tuto_reconstruction.html)
* [CGAL smoothing strategies](https://doc.cgal.org/latest/Point_set_processing_3/index.html#Point_set_processing_3Smoothing)
* [Journal Article "Contraint-Based Point Set Denoising using normal voting tensor and restricted quadratic error metrics"](https://ms-math-computer.science/preprint/2018_YRSZP_Denoising.pdf)
* [Preprint of the Journal Article](https://ms-math-computer.science/preprint/2018_YRSZP_Denoising.pdf)

**Required Skills**: C++14, Geometry Processing, Linear Algebra

**Contact**: m.skrodzki@tudelft.nl

**Duration**: 175h (350h with the extension)



### Approximated (Discrete) Centroidal Voronoi Diagrams
**Mentors**: Sébastien Loriot and Sébastien Valette

**Project description:**
Approximated Centroidal Voronoi Diagrams (ACVD) [1] proposes a robust and efficient approach for mesh simplification.
There already exists an implementation of the papers [2,3,4] using the VTK Library [1].
This project aims to implement the same functionalities via the CGAL library.
The contribution can be incremental. Coding the simple uniform simplification algorithm [2]
should be relatively easy, while more complex metrics (anisotropic, quadric-based) [3],
and simplification with guarantees [4] are more demanding.

**References:**
* [1] ACVD source code : [https://github.com/valette/ACVD](https://github.com/valette/ACVD)
* [2] S. Valette and J.-M. Chassery, Approximated Centroidal Voronoi Diagrams for Uniform Polygonal Mesh Coarsening, Computer Graphics Forum (Eurographics 2004 proceedings), Vol. 23, No. 3, September 2004, pp. 381-389. [PDF](https://hal.archives-ouvertes.fr/hal-00534535)
* [3] S. Valette,J.-M. Chassery and R. Prost, Generic remeshing of 3D triangular meshes with metric-dependent discrete Voronoi Diagrams, IEEE Transactions on Visualization and Computer Graphics, Volume 14, no. 2, pages 369-381, 2008. [PDF](https://hal.archives-ouvertes.fr/hal-00537025)
* [4] M. Audette, D. Rivière, M. Ewend, A. Enquobahrie, and S. Valette, "Approach-guided controlled resolution brain meshing for FE-based interactive neurosurgery simulation", Workshop on Mesh Processing in Medical Image Analysis, in conjunction with MICCAI 2011., Toronto, Canada, pp. 176--186, 09/2011.


**Required Skills:** C++14, Geometry Processing, Mesh Processing

**Contact:** sebastien.loriot@cgal.org

**Duration:** 350h

### Enhancing the 2D Regularized Boolean Operation Demo
**Mentor**: Efi Fogel

**Project description:**
The new demonstration program of the "2D Regularized Boolean Operations" package demonstrates various operations on polygons, such as, union, intersection, and Minkowski sum. It also demonstrates the application of several operations in a pipeline fashion. The demo has not been published yet; it requires a few enhancements, such as the support of Boolean operations on general polygons bounded by non-linear curves.

**Required Skills:** Qt5, geometry, code development tools (e.g., git), and C++14 proficiency

**Contact:** efifogel@gmail.com

**Duration:** 350h

### Demonstrating 2D Arrangements Embedded on the Sphere
**Mentor**: Efi Fogel

**Project description:**
Recently the "2D Arrangement" package of CGAL has been enhanced with the support of 2D arrangement of geodesic arcs embedded on the sphere. Demonstrating such an arrangement graphically requires rendering in three dimensions, a.k.a. 3D graphics. This project consists of two parts:
1. Implementing a simple drawing program that displays any given arrangement
2. Enhancing the 2D Arrangement demo program to display arrangements on the sphere

**Required Skills:** Qt5, geometry, 3D graphics, code development tools (e.g., git), and C++14 proficiency

**Contact:** efifogel@gmail.com

**Duration:** 350h

### Intrinsic Delaunay Triangulations
**Mentor**: Mael Rouxel-Labbé

**Project description:**
Intrinsic Delaunay triangulations (IDT) are a way to improve the quality of the elements of a mesh through remeshing that preserves geometry. IDTs are employed deep within the CGAL [Heat Method](https://doc.cgal.org/latest/Heat_method_3/index.html#Chapter_HeatMethod) package. This project consists in generalizing Heat Method's IDT to a [BGL Graph Adapter](https://doc.cgal.org/latest/BGL/group__PkgBGLAdaptors.html) to make it usable within other types of mesh processing algorithms. IDT have further been improved in more recent papers, which our implementation could be enhanced with.

**References:**
* The Heat Method for Distance Computation: https://www.cs.cmu.edu/~kmcrane/Projects/HeatMethod/paper.pdf
* Navigating Intrinsic Triangulations: https://www.cs.cmu.edu/~kmcrane/Projects/NavigatingIntrinsicTriangulations/index.html
* Geometry Processing with Intrinsic Triangulations: https://markjgillespie.com/Research/int-tri-course/int_tri_course.pdf

**Required Skills:** Geometry Processing, C++14

**Contact:** mael.rouxel.labbe@geometryfactory.com

**Duration:** 175h

### Octree-based (Screened) Poisson Reconstruction
**Mentors**: Mael Rouxel-Labbé and Pierre Alliez

**Project description:**
Poisson Surface reconstruction is one of the most classic surface reconstruction algorithms. An implementation exists within CGAL in the package [Poisson Surface Reconstruction](https://doc.cgal.org/latest/Poisson_surface_reconstruction_3/index.html#Chapter_Poisson_Surface_Reconstruction). Contrary to the seminal paper, our implementation is based on Delaunay triangulations rather than octrees, for historical reasons: at the time of the implementation, there was no octree within CGAL. Improvements have been made to the Poisson reconstruction method in newer papers, specifically the so-called Screened Poisson reconstruction. Unfortunately, this improvement does not translate very well to our triangulation-based implementation. In a very recent release, octrees have finally made it into CGAL. The scope of this project is to re-implement the current Poisson surface reconstruction method but using the CGAL octree as the underlying structure. If the project is progressing well, we will also implement the enhanced "Screened Poisson reconstruction" algorithm.

**References:**
* Poisson Surface Reconstruction: https://www.cse.iitd.ac.in/~mcs112609/poission.pdf
* Screened Poisson Reconstruction: https://www.cs.jhu.edu/~misha/MyPapers/ToG13.pdf
* https://github.com/mkazhdan/PoissonRecon

**Required Skills:** Geometry Processing, C++14

**Contact:** mael.rouxel.labbe@geometryfactory.com

**Duration:** 350h

### Upgrading the 3D Demo to Qt6
**Mentor**: Andreas Fabri

**Project description:**
All CGAL algorithms dealing with 3D objects are integrated in a GUI application, currently named the Polyhedron demo. While it was in the very beginning really only a demo to visualize a polyhedral surface, this software has grown into a powerful tool that is useful for CGAL developers and CGAL users.

By the end of May 2023, the latest version of Qt5 (version [5.15](https://www.qt.io/blog/qt-5.15-released) will no longer be supported by qt.io, and all users should migrate to Qt6 as soon as possible. The goal of this project is to [port all Qt code of CGAL from Qt5 to Qt6](https://doc.qt.io/qt-6/portingguide.html). A secondary goal will be to migrate our OpenGL code to the new [Qt Shader Tools](https://doc.qt.io/qt-6/qtshadertools-index.html).

In addition, we have a list of small bugs that should be fixed, as well as several feature requests.

**Required Skills:** Qt6, OpenGL/Vulkan shaders

**Contact:** andreas.fabri@geometryfactory.com

**Duration:** 175h or 350h

### Clustering 3D point clouds
**Mentors**: Pierre Alliez, Mael Rouxel-Labbe

**Project description:**
The CGAL library offers a component for point set processing. We have recently devised a novel algorithm (not yet published) for clustering 3D point clouds, enriched with unoriented normal attributes. Similar to the popular K-means algorithm, the clustering algorithm alternates partitioning and generator updating, where the generators are 3D points representative of the clusters. An optional step can derive a surface triangle mesh connecting the generators to obtain a concise mesh reconstruction algorithm. The objective of this project is to turn our research prototype into a novel component for the CGAL library, with a generic design, modular steps and a documentation for users and developers.

**Required Skills:** generic C++, 3D point clouds, knowledge of k-means clustering, basic knowledge in linear algebra

**Contact:** pierre.alliez@inria.fr

**Duration:** 175h

### Add Curvature Adaptative Remeshing
**Mentors**: Jane Tournois and Sébastien Loriot

**Project description:**
CGAL provides a way to isotropically remesh a triangle mesh using the function [`isotropic_remeshing()`](https://doc.cgal.org/latest/Polygon_mesh_processing/group__PMP__meshing__grp.html#gad3d03890515ae8103bd32a30a3486412)
based on [1] (+ some internal enhancement to handle constrained edges, constrained vertices, ...). The goal of this project is to extend the function to incorporate curvature adaptative edge length as described in [2]. [#4891](https://github.com/CGAL/cgal/pull/4891) is the initial step containing the update of the API of the remeshing function to implement the new functionality.

- [1] M. Botsch and L. Kobbelt. A remeshing approach to multiresolution modeling. In Proceedings of the 2004 Eurographics/ACM SIGGRAPH symposium on Geometry processing, pages 185–192. ACM, 2004.
- [2] [Dunyach M, Vanderhaeghe D, Barthe L, Botsch M. Adaptive Remeshing for Real-Time Mesh Deformation. In: Eurographics Short Papers. 2013: 29-32.](https://hal.archives-ouvertes.fr/hal-01295339/document)

**Required Skills:** C++14, Geometry Processing

**Contact:** jane.tournois@geometryfactory.com

**Duration:** 175h

### Non-rigid Iterative Closest Point

**Mentors**: Roberto M. Dyke and Mael Rouxel-Labbe

**Project description:**
Non-rigid Iterative Closest Point, or N-ICP for short, (as described [1]) is a classic method used for the registration of non-rigidly deforming shapes. Non-rigid registration seeks to find a series of transformations that aligns one surface to another. This process is a necessary step prior to performing tasks such as shape analysis, dynamic surface reconstruction, and object retrieval. As well as its simplicity, a key benefit of the N-ICP algorithm is its extensibility, allowing it to be adapted/enhanced for specific applications. Currently, there is no implementation of N-ICP within CGAL. This project seeks to develop a novel component for the CGAL library that follows the common design practices used in Open Source projects. For the novice in linear algebra, this project offers an excellent opportunity to be guided through the process of designing a large-scale linear system, and use linear solver libraries.


 - [1] Sofien Bouaziz, Andrea Tagliasacchi, Hao Li, and Mark Pauly. 2016. "Modern techniques and applications for real-time non-rigid registration," In SIGGRAPH ASIA 2016 Courses, Association for Computing Machinery. doi: 10.1145/2988458.2988490.

**Required Skills:** C++ proficiency, code development tools (e.g., git), basic knowledge of linear algebra (e.g., matrix multiplication, inner products)

Contact: roberto-marco.dyke@inria.fr

Duration: 350h



### CGAL Python Bindings: type annotations and examples
**Mentor**: Efi Fogel

**Project description:**
Recently we have developed a system that can be used to generate Python bindings for almost every function and class template in CGAL.
The system can automatically generate, what is commonly referred to as stub files, which provides type-annotations for the Python wrappers.
The type annotation stubs are generated by a script that is fed by files that describe the model-concept and concept-refinement relations.
This project consists of two parts:
1. Adding Python bindings that are currently missing.
2. Completing the type annotation generation.(Populating the input data for the stub-file generation and enhancing the generation script if necessary.
3. Porting of CGAL examples to Python.

**Required Skills:** code development tools (e.g., git), C++17 proficiency, cmake, and Python

**Contact:** efifogel@gmail.com

**Duration:** 175h


## Information Candidates Should Supply
The application process has several steps. Before contacting anybody verify that you are eligible (Check section 7.1 of the official [rules](https://summerofcode.withgoogle.com/rules)). The next step is to contact the mentor
of the project you are interested in. You have to convince him that you are the right person to get the job
done. The next step is to work out more details and to contact the mentoring organization by providing
the following information by email to [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr):

* Project:
  * Select a project in the list and provide your personal and detailed description. If you wish to work on another idea of your own, we are pretty open as long as this serves the goal of consolidating CGAL as a whole.
  * Provide a proposal of a technical solution with your envisioned methodology. The more detailed the better.
  * Explain how the solution will be available to the user, in which form. Do not forget the documentation, unitary tests and cross-platform aspects.
  * Provide a realistic schedule with objectives (one every two weeks for example) and deadlines. Focus on mid-term objectives as well as on the final evaluation.


* Personal data:
  * First name, last name, affiliation and geographical location.
  * A brief list of the main studies and programming courses attended, with ranking.
  * List of the most important software projects contributed and success.
  * Which are your best skills in terms of programming and scientific computing?
  * In general what is your taste in terms of programming? language, methodology, team work, etc.
  * Is there anything that prevents you from working full time on the project during the program period?
  * How do you see your involvement after the program ends? Do you see yourself pushing the project further, or do you see yourself contributing to other CGAL projects?
  * Are you more interested in the theory/scientific aspect of CGAL, or do you feel more like a hacker?
  * What are your long-term wishes in terms of job?

## Previous Project Ideas and Successful Projects
* [2022](GSoC_2022)
* [2021](GSoC_2021)
* [2020](GSoC_2020)
* [2019](GSoC_2019)
* [2018](GSoC_2018)
* [2017](https://www.cgal.org/gsoc/2017.html)
* [2016](https://www.cgal.org/gsoc/2016.html) (not accepted)
* [2015](https://www.cgal.org/gsoc/2015.html) (not accepted)
* [2014](https://www.cgal.org/gsoc/2014.html)
* [2013](https://www.cgal.org/gsoc/2013.html)
* [2012](https://www.cgal.org/gsoc/2012.html)
* [2011](https://www.cgal.org/gsoc/2011.html)
* [2010](https://www.cgal.org/gsoc/2010.html)
