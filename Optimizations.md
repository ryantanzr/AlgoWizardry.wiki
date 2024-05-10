# C# Assemblies

Similar to go modules in my previous project, C# assemblies help modularize selected dependencies which provide the following benefits:

1. `Faster compile times`: By default, the unity engine has a large .dll file containing all dependencies. By defining individual, smaller modules. The universal file becomes smaller and thus compiles faster.
2. `Improved code organisation`: Assemblies promote modularity by allowing you to group related scripts together. This makes your codebase easier to understand, navigate, and maintain. Namespaces within assemblies further enhance organization by providing a way to categorize classes and avoid naming conflicts.
3. `Encapsulation and Reusability`: Assemblies can control access to classes and functionality. This helps enforce encapsulation principles and prevents unintended changes from other parts of your code. Additionally, well-defined assemblies with clear dependencies can be reused in other Unity projects, saving development time.
4. `Platform-Specific Code`: Assemblies allow you to mark scripts for specific platforms. This is useful for code that only works on certain devices (e.g., VR or mobile) or uses platform-specific APIs. Scripts in a platform-specific assembly won't be compiled for other platforms, reducing build size.
5. `Conditional Compilation`: Assembly definitions can be used for conditional compilation based on pre-defined symbols.  This allows you to write code that works with different versions of plugins or libraries, making your project more adaptable.