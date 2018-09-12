# Introduction

PyBGL is is inspired from the [https://www.boost.org/doc/libs/1_68_0/libs/graph/doc/](Boost Graph Library (BGL)). 

Contrary to [graph-tool](https://graph-tool.skewed.de/), the goal is not to offer an efficient wrapping of libboost in python. The goal here is to provide a pure python implementation. Hence the debugging and the installation is easier.

# Overview

PyBGL focuses on two parts of the Boost library:
* `property map`: they are one of the cornerstone to design algorithm with low assumptions concerning the parameters.
* `graph`: this part of Boost is related to graph structure and well-known graph algorithms (e.g. Depth First Search, Breadth First Search, Dijkstra's algorithm, Tarjan's algorithm, etc.)
