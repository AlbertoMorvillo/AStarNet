# AGENTS.md

## Project overview

**AStarNet** is a C# project targeting .NET 10. The solution file is `AStarNet.sln`.

Before making changes, inspect the existing project structure, architecture, and code conventions.

## Working rules

- Read the relevant existing code before making changes.
- Make only the changes required by the user's request.
- Preserve the current architecture, naming conventions, and coding style.
- Do not add or update external NuGet packages unless explicitly requested.
- Do not modify generated files.
- Do not delete or rename public types or members unless explicitly requested.
- Do not use `InternalsVisibleTo` or otherwise expose internal implementation details to test or external assemblies.
- Test only the public API. If behavior cannot be tested without accessing internal members, omit that test.
- Prefer small, focused changes over large refactors.
- Avoid unrelated cleanup or refactoring.

## Code style

- Use file-scoped namespaces.
- Place each top-level class, struct, record, interface, enum, or delegate in its own file. Nested types may remain in
  the file of their containing type.
- Respect the project's existing nullable reference type configuration.
- Use explicit and descriptive names.
- Write all code comments and documentation, including XML documentation, README files, and wiki content, in clear,
  neutral American English (en-US).
- Use terminology and spelling consistent with .NET APIs, such as `canceled` (as in `OperationCanceledException`),
  `recognized`, `behavior`, and `color`.
- Use imperative or neutral wording in comments.
- Add XML documentation to all classes, structs, enums, properties, constructors, and methods.
- Avoid comments that merely repeat what the code already expresses.
- Avoid unnecessary abstractions.
- Follow the formatting and organization used by existing files.

### Performance and readability

- Prioritize correctness, then meaningful performance improvements, then readability.
- When multiple correct solutions are available, prefer the one with lower computational and memory overhead, provided that the improvement is meaningful and does not significantly reduce readability.
- After performance requirements are satisfied, make the implementation as clear and readable as possible.
- Avoid premature or speculative micro-optimizations that make the code harder to understand without a meaningful benefit.
- Avoid overly complex inline expressions.
- Split long expressions, deeply nested calls, and complex conditions into clearly named intermediate variables or helper methods.

### Member access, types, and collections

- Qualify access to members of the current instance with `this.`.
- Prefer explicit type declarations over `var` when the type is short and immediately readable.
- Use `var` only when the resulting type remains obvious from the assignment expression.
- Do not use `var` for primitive types or other simple types.
- Use concrete types for local variables unless an interface is necessary for the implementation. Prefer interfaces at
  API boundaries, such as public signatures and properties, where abstraction provides a meaningful benefit.
- Prefer tuple deconstruction when tuple elements are immediately consumed as separate values. Keep a named tuple
  variable when the tuple itself is passed around or treated as a single value.
- Use collection expressions only when they preserve the intended behavior and either improve performance or are
  certain not to reduce performance while making the code meaningfully easier to read. Never accept a performance
  regression for a stylistic or aesthetic improvement, regardless of its size. When performance equivalence is
  uncertain, keep the construction explicit.
- Keep construction explicit when the code depends on a specific collection type, comparer, capacity, constructor
  behavior, mutability, instance identity, or enumeration behavior.
- When a collection expression targets an interface, use it only when the concrete representation does not matter.
  Preserve explicit arrays, lists, iterators, and other representations when that distinction is part of a test.
- Treat analyzer suggestions for collection expressions as prompts for review, not as required changes.

### Type declarations and constructors

- Before converting an existing type from one of the following forms to another, explain why and ask for explicit
  confirmation: `class`, `record class`, `struct`, or `record struct`.
- Do not use primary constructors.
- Use traditional constructor declarations with an explicit constructor body.

## Regions

When a class is large enough to benefit from regions, use the following order:

1. Constants
2. Fields
3. Constructors and finalizers
4. Properties and indexers
5. Events
6. Operators and conversions
7. Public methods
8. Internal methods
9. Protected methods
10. Private methods
11. Nested types

Within the fields section, place static fields before instance fields. Within each method section, place static methods
before instance methods when this improves readability. Do not split them into separate regions solely for ordering.

Do not add empty regions.

## Validation

After making changes:

1. Do not automatically restore dependencies, build the solution, or run tests.
2. Assess whether a build is warranted based on the scope and risk of the changes.
3. Tell the user when a build is recommended and briefly explain why.
4. Run the build only after receiving explicit confirmation from the user.
5. When a build is confirmed, identify the solution file (`.sln` or `.slnx`). If no solution exists, use the relevant
   project files (`.csproj`). Restore dependencies if necessary, build the entire solution or the selected projects,
   and run the relevant existing tests unless the user requests a narrower validation scope.
6. After the confirmed build and tests, run both read-only checks below unless the user requests a narrower scope.
   Set `$targetPath` to the actual solution or project path. For multiple projects without a solution, repeat the
   checks for each project.

   ```powershell
   dotnet format style "$targetPath" --verify-no-changes --severity info --no-restore --verbosity normal
   dotnet format analyzers "$targetPath" --verify-no-changes --severity info --no-restore --verbosity normal
   ```

   These commands can return a nonzero exit code when they find applicable changes. Do not apply their suggested
   fixes automatically. Review each diagnostic against the project rules and the intent of the affected code.
7. Report build warnings, failing tests, and analyzer diagnostics, including informational diagnostics.
8. Summarize every modified file.
