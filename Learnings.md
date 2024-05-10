# Union-Find Data Structure

Union-Find is a data structure that efficiently manages disjoint sets (sets that don't have any elements in common) within a larger set.  It supports two primary operations:

* `Union`: Merges two disjoint sets into a single set.
* `Find`: Determines which set a particular element belongs to.

The Union-Find structure itself is useful for `cycle detection` and `constructing spanning trees`. However, to ensure a `minimum spanning tree`(one with the least total edge cost), Union-Find is often used in conjunction with algorithms like `Kruskal's algorithm`, which considers edge costs during the merging process.

Similar to `equivalence classes` in discrete mathematics, each set in Union-Find has a representative element. This element acts as a reference point for the entire partition.

## Optimizations
Union-Find implementations often employ optimization techniques to improve performance. These techniques involve heuristics like:

* `Partition Size Heuristic`: Assigns a size to each set, and during a union operation, the smaller set is merged into the larger one. This helps balance the tree structure.
* `Rank Heuristic`: Assigns a rank to each element, which increases as elements get merged. This ensures trees with smaller ranks get attached to trees with larger ranks, keeping the overall structure flatter.

 These optimizations, combined with a technique called `path compression` (where every node points directly to the root of its set), can significantly improve the efficiency of Union-Find operations.

## Implementation-Specific Notes
For this implementation, it uses the `size heuristic` to support an uncommon operation as `split` which aims to undo the Union operation

