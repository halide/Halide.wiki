## Detailed Description

The [apps folder](https://github.com/halide/Halide/tree/master/apps) in the Halide repository already contains a list of applications. This project seeks to expand the list of applications by including new image processing, computer vision, deep learning, and physics simulation pipelines. We want to use these applications for benchmarking the Halide compiler, training the cost model of our machine learning based autoschedulers, demonstrating the capability of Halide, and understanding our compiler passes.

We plan to implement a subset of the following algorithms in Halide:
- Edge-aware image filtering: [Fast Guided Filter](http://kaiminghe.com/eccv10/), [Domain Transform Filter](https://www.inf.ufrgs.br/~eslgastal/DomainTransform/), [Adaptive Manifold Filter](https://www.inf.ufrgs.br/~eslgastal/AdaptiveManifolds/)
- Deep learning architectures: [Transformer](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)), [LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory), [NeRF](https://www.matthewtancik.com/nerf)
- Fluid simulation: [Stable Fluids](https://www.asu.edu/courses/che331/cfd_games.pdf), [Lattice Boltzmann Methods](https://medium.com/swlh/create-your-own-lattice-boltzmann-simulation-with-python-8759e8b53b1c)
- [Convolutional Pyramids](https://www.cs.huji.ac.il/labs/cglab/projects/convpyr/) (including the training part using Halide's automatic differentiation feature)
- Feature detection: [SURF](https://docs.opencv.org/master/df/dd2/tutorial_py_surf_intro.html), [ORB](https://docs.opencv.org/master/d1/d89/tutorial_py_orb.html)

The student will first study and understand the algorithms (all algorithms above have public code available), then implement the corresponding Halide algorithms. They are encouraged to discuss with Halide developers and come up with new algorithms to implement.

## Expected Outcomes

- Implement at least two of the above listed algorithms in Halide, along with baseline Halide CPU schedules.

Optional stretch goal(s):
- Implement more algorithms.
- Optimize the schedules for both CPUs and GPUs.
- Test existing Halide autoschedulers on these algorithms and compare to manually written schedules.

## Required Skills

Experience in either C++ or Python is required for learning Halide. The students will need to learn to program in Halide.
Depending on the types of applications to implement, basic knowledge of computer vision, computer graphics, or linear algebra are preferred but not required. 

## Difficulty Level

Easy if the student is already familiar with the algorithms above. Medium if not.

## Mentors

* [@BachiLi](https://github.com/BachiLi/) (Tzu-Mao Li)
