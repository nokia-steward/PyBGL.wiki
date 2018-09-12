# Introduction

PyBGL is is inspired from the [Boost Graph Library (BGL)](https://www.boost.org/doc/libs/1_68_0/libs/graph/doc/). 

Contrary to [graph-tool](https://graph-tool.skewed.de/), the goal is not to offer an efficient wrapping of libboost in python. The goal here is to provide a pure python implementation. Hence the debugging and the installation is easier.

# Overview

PyBGL focuses on two parts of the Boost library:

`property map`: they are one of the cornerstone to design algorithm with low assumptions concerning the parameters.

`graph`: this part of Boost is related to graph structure and well-known graph algorithms. PyBGL provides classes for directed and undirected graphs. Currently, the following algorithms are supported in PyBGL:
* [Depth First Search](https://en.wikipedia.org/wiki/Depth-first_search),
* [Breadth First Search](https://en.wikipedia.org/wiki/Breadth-first_search),
* [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm),
* [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm)

# Is PyBGL simple to use?

* Take a to look our [tests scripts](https://github.com/nokia/PyBGL/tree/master/tests) to see some simple examples. they are meant to be short, quite complete and as simple as possible. This is a good start to understand how to use this module.
* If you are used to Boost, this will be easy because the function are named in the same way and the design is similar.
