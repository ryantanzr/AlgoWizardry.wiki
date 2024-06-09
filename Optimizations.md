# C# Assemblies (in Unity)

[C# Assemblies](https://learn.microsoft.com/en-us/dotnet/standard/assembly/) | 
[C# Assemblies in Unity](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html)

Similar to go modules in my previous project, C# assemblies help modularize selected dependencies which provide the following benefits:

1. `Faster compile times`: By default, the unity engine has a large .dll file containing all dependencies. By defining individual, smaller modules. The universal file becomes smaller and thus compiles faster.
2. `Improved code organisation`: Assemblies promote modularity by allowing you to group related scripts together. This makes your codebase easier to understand, navigate, and maintain. Namespaces within assemblies further enhance organization by providing a way to categorize classes and avoid naming conflicts.
3. `Encapsulation and Reusability`: Assemblies can control access to classes and functionality. This helps enforce encapsulation principles and prevents unintended changes from other parts of your code. Additionally, well-defined assemblies with clear dependencies can be reused in other Unity projects, saving development time.
4. `Platform-Specific Code`: Assemblies allow you to mark scripts for specific platforms. This is useful for code that only works on certain devices (e.g., VR or mobile) or uses platform-specific APIs. Scripts in a platform-specific assembly won't be compiled for other platforms, reducing build size.
5. `Conditional Compilation`: Assembly definitions can be used for conditional compilation based on pre-defined symbols.  This allows you to write code that works with different versions of plugins or libraries, making your project more adaptable.

# C# Delegates

[Delegate usage](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/using-delegates)

An old concept I revisited. Discovered during my polytechnic days for a more event-based coding style, delegates are object-oriented, type safe, and secure. They provide the following benefits for a project:

1. `Loose coupling`: The subscribing code doesn't need to know the specifics of the event source or how the event is raised. It just needs to implement the functionality expected by the delegate signature.
2. `Improved code reusability`: By separating event handling from the source, you can reuse the same delegate across different parts of your code. This reduces code duplication and promotes modularity.
3. `Code Flexibility`: > 1 function can be subscribed/invoked by the delegate

# Union-Find
[Union-Find Wikipedia](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)

Union-Find implementations often employ optimization techniques to improve performance. These techniques involve heuristics like:

* `Partition Size Heuristic`: Assigns a size to each set, and during a union operation, the smaller set is merged into the larger one. This helps balance the tree structure.
* `Rank Heuristic`: Assigns a rank to each element, which increases as elements get merged. This ensures trees with smaller ranks get attached to trees with larger ranks, keeping the overall structure flatter.

 These optimizations, combined with a technique called `path compression` (where every node points directly to the root of its set), can significantly improve the efficiency of Union-Find operations.
