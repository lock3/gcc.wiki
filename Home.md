This repository implements a number of extension to the C++ Programming Language.

Instructions on building the extended compiler can be found on the wiki [here](https://github.com/lock3/gcc/wiki/Building-GCC).

There are two main branches of interest:

* [`contracts`](https://github.com/lock3/gcc/tree/contracts) ([wiki](https://github.com/lock3/gcc/wiki/contracts)) contains an implementation of pre-c++20 contracts including several extensions. 
* [`contract-labels`](https://github.com/lock3/gcc/tree/contract-labels) ([wiki](https://github.com/lock3/gcc/wiki/contract-labels)) contains an implementation of pre-c++20 contracts with a label based approach for determining concrete semantics.
* [`combined`](https://github.com/lock3/gcc/tree/combined) ([wiki](https://github.com/lock3/gcc/wiki/combined)) is the `contracts` branch merged with the [upstream WIP modules branch](https://github.com/lock3/gcc/tree/devel/c%2B%2B-modules) plus a few extra features to make contracts play nicely with modules.
