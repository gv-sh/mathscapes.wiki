Name conflicts usually arise when:

- You’re working with similar functions that operate on different data types (e.g., matrix vs. vector).
- You’re trying to maintain consistency while introducing a new function that could be confused with an existing one.

# Type-Specific Naming
- If a function operates on a specific data type (matrix, vector, scalar), include the type in the function name. This eliminates ambiguity and prevents conflicts.

Examples:
- Instead of having a generic `add` function, differentiate with `addMatrix`, `addVector`, and `addScalar`.

# Functional Scoping
- Use modules or namespaces to organize similar functions and reduce name conflicts. For example, matrix operations could live in a matrix module, vector operations in a vector module, and scalar operations in scalar.

Examples:
- `matrix.add`, `vector.add`, and `scalar.add` are scoped within their respective modules, preventing conflicts while maintaining simplicity in the function names.

# Suffixes and Prefixes for Clarity
- If the same function could be applied to multiple contexts, use suffixes or prefixes to distinguish between them.

Examples:
- `addRowMatrix` and `addColumnMatrix` if dealing with matrices with distinct row and column operations.
- `normalizeMatrix` and `normalizeVector` for normalization of different data types.

# Avoid Overloading for Different Semantics:
- Avoid using the same name for functions that might behave differently depending on the input, even if TypeScript allows overloads. This can lead to user confusion and increase the learning curve of the library.

Examples:
- Instead of using the same `multiply` function for both scalar and matrix multiplication, separate them as `multiplyMatrix` and `multiplyScalar`.

# Versioning for Significant Changes:
- If you introduce new functions or reorganize existing ones, consider versioning API and making breaking changes only with major version releases. This ensures backward compatibility and prevents conflicts in naming conventions as the library evolves.

# Namespace-like Prefixing (When Necessary):
- If name conflicts arise within the same module (especially for very similar functions), use prefixes to create namespaces within the function names.

Examples:
- For a function that handles complex matrix operations, you could use `complexAddMatrix` or `simpleAddMatrix`, depending on the context of the operation.
