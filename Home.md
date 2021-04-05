## Adding tensor support to Boost::uBLAS

This wiki describes the Boost's 2018 GSoC project: adding tensor support to Boost's uBLAS


***

### General
#### Boost​
Boost is a collection of free, peer-reviewed C++ libraries, see [here](https://github.com/boostorg). We emphasize libraries that work well with the C++ Standard Library. Boost libraries are intended to be widely useful, and usable across a broad spectrum of applications. The Boost license encourages both commercial and non-commercial use.

#### Boost.uBlas
Boost.uBLAS (aka Basic Linear Algebra Subroutines), is part of collection of the Boost C++ Libraries and 
provides BLAS level 1, 2, 3 functionality for dense, packed and sparse matrices, see [here](https://github.com/boostorg/ublas). The design and implementation unify mathematical notation via operator overloading and efficient code generation via expression templates.

#### Google Summer of Code (GSoC)
Google Summer of Code is a global program focused on bringing more student developers into open source software development. More information can be found [here](https://summerofcode.withgoogle.com/). A project description on the GSoC site can be found [here](https://summerofcode.withgoogle.com/archive/2018/projects/6064119220273152/).


***

### Project

#### Proposal
The initial GSoC 2018 project proposal from Boost.uBLAS is to add tensors to the uBLAS library. The proposal can be found [here](https://github.com/boostorg/boost/wiki/Boost-Google-Summer-of-Code-2018#project-2--add-support-for-tensors). My project proposal for Boost and GSoC can be found [here](https://github.com/BoostGSoC18/tensor/wiki/Project-Proposal).

#### Mentors
My mentors were [David Bellot](https://github.com/yimyom) and [Stefan Seefeld](https://github.com/stefanseefeld).

#### Milestones and Tasks
According to my project proposal, I have defined **seven** milestones each of which are two weeks heavy. Every milestone contains several issues or tasks. All milestones and thus issues are completed. A complete list of all completed issues is provided witin the kanban board [done](https://github.com/BoostGSoC18/tensor/projects/1#column-2787605) column.

1. [Community Bonding](https://github.com/BoostGSoC18/tensor/milestone/2) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/2?closed=1).
2. [Tensor Template Class](https://github.com/BoostGSoC18/tensor/milestone/1) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/1?closed=1)
3. [Interoperability](https://github.com/BoostGSoC18/tensor/milestone/4) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/4?closed=1)
4. [Expression Templates](https://github.com/BoostGSoC18/tensor/milestone/3) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/3?closed=1)
5. [Tensor Contraction](https://github.com/BoostGSoC18/tensor/milestone/5) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/5?closed=1)
6. [Einstein Notation](https://github.com/BoostGSoC18/tensor/milestone/6) with completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/6?closed=1)
7. [Documentation](https://github.com/BoostGSoC18/tensor/milestone/7) with the completed [tasks](https://github.com/BoostGSoC18/tensor/milestone/7?closed=1)


#### Proposals for uBLAS
Important discussion topics and proposals for uBLAS can be found on the kanban board [proposals](https://github.com/BoostGSoC18/tensor/projects/1#column-2788019) column.

#### Future Work for uBLAS.Tensor project
Future work for this tensor extentsion of uBLAS can be found on the kanban board [future work](https://github.com/BoostGSoC18/tensor/projects/1#column-2802493) column.


***

### Implementation

#### Branch
All the branch information during the whole process of GSoC 2018, including issues, milestones and the kanban board are in the branch [tensor](https://github.com/BoostGSoC18/tensor) that is a fork of [uBLAS](https://github.com/boostorg/ublas) and for which this wiki is written for. My total contribution (number of total commits, etc.) can be viewed [here](https://github.com/BoostGSoC18/tensor/graphs/contributors).

#### Commit List
The commit list can be found [here](https://github.com/BoostGSoC18/tensor/commits).

#### Source Code
Source code of the tensor extension is placed within the [tensor](https://github.com/BoostGSoC18/tensor/tree/tensor/include/boost/numeric/ublas/tensor) folder. However, all necessary header files are included in the file [tensor.hpp](https://github.com/BoostGSoC18/tensor/blob/tensor/include/boost/numeric/ublas/tensor.hpp). 

#### Modifications
With only few exceptions, the original code of the uBLAS's development branch has not been modified. Details about implementation and design differing from the development branch is given [here](https://github.com/BoostGSoC18/tensor/wiki/Modification).

#### Documentation
An overview of the code is described on the [documentation](https://github.com/BoostGSoC18/tensor/wiki/Documentation#general) page. Template class and function interfaces are also explained in more detail in HTML format within [doc](https://github.com/BoostGSoC18/tensor/tree/tensor/doc) folder.

#### Unit-Tests
The extension is heavily tested using the latest features of the [boost test library](https://www.boost.org/doc/libs/1_67_0/libs/test/doc/html/index.html) where almost all tests are templated for data type template parameter using fixtures for different shape extents. All tests are stored in [test/tensor](https://github.com/BoostGSoC18/tensor/tree/tensor/test/tensor).

#### Example Code
Example code is placed in the [example](https://github.com/BoostGSoC18/tensor/tree/tensor/examples/tensor) folder.

#### Diff Comparison
A diff comparison between the development branch and this tensor branch is given [here](https://github.com/boostorg/ublas/compare/develop...BoostGSoC18:tensor). The tensor branch can be **automatically merged** into the development branch.


***

### Acknowledgement
I would like to thank both of my mentors and especially Stefan. We had very open discussions about the design of the tensor extension. I enjoyed it very much. 


