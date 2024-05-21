# Union-Find Data Structure

Union-Find is a data structure that efficiently manages disjoint sets (sets that don't have any elements in common) within a larger set.  It supports two primary operations:

* `Union`: Merges two disjoint sets into a single set.
* `Find`: Determines which set a particular element belongs to.

The Union-Find structure itself is useful for `cycle detection` and `constructing spanning trees`. However, to ensure a `minimum spanning tree`(one with the least total edge cost), Union-Find is often used in conjunction with algorithms like `Kruskal's algorithm`, which considers edge costs during the merging process.

Similar to `equivalence classes` in discrete mathematics, each set in Union-Find has a representative element. This element acts as a reference point for the entire partition.

## Implementation-Specific Notes
For this implementation, it uses the `size heuristic` to support an uncommon operation as `split` which aims to undo the Union operation

# Unity Unit Testing Framework

An integration of NUnit library, which is an open-source unit testing library for .Net languages. UTF currently uses NUnit version 3.5.This framework allows us to create unit tests for our unity scripts, ensuring:

* Improved code quality: Catching bugs early before constructing a game scene
* Confidence boost: By way of the created safety net
* Faster development: Lesser time bug squashing