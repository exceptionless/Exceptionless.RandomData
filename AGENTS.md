# Exceptionless.RandomData

The generators and `EnumerableExtensions.Random<T>()` live in [RandomData.cs](src/Exceptionless.RandomData/RandomData.cs). Start with the affected method and its cases in [RandomDataTests.cs](test/Exceptionless.RandomData.Tests/RandomDataTests.cs).

- Preserve public bounds, nullability, argument validation and thread safety. Follow the existing choice of random source for the method being changed and the repository's `.editorconfig`.
- For a bug, extend the nearest test to demonstrate the failure before changing the method. Assert observable boundaries or invariants; don't require a particular sequence from an unseeded generator.
- The test project's root namespace is `Exceptionless.Tests` so the generated xUnit namespace doesn't shadow the `RandomData` type. Test parallelization is disabled in `Properties/AssemblyInfo.cs`.

## Verification

From the repository root, build the solution and run the xUnit executable for each framework in the test project. A pass on one target isn't evidence for the other. No application test is needed for a documentation-only edit.

```bash
dotnet build Exceptionless.RandomData.slnx
dotnet run --project test/Exceptionless.RandomData.Tests -f net8.0
dotnet run --project test/Exceptionless.RandomData.Tests -f net10.0
```
