# Test quality

Applies to test projects (`*.Tests`, `*Tests.cs`; xUnit/NUnit/MSTest) and files, and to the tests of changed functions.

- Test behaviour through the public interface. Do not assert on private
  methods, internal call order, or internal state.
- Do not mock what you own. Use real in-memory implementations or fakes for
  repositories and services. Mock only external boundaries (network, time, filesystem).
- Every feature has at least one test for the failure path (invalid input,
  dependency throws, empty result).
- One behaviour per test. The name describes the behaviour in plain words:
  `returns 404 when the order does not exist`.
- No logic in tests — no loops, no conditionals. Write separate tests or a
  parameterized test (`[Theory]`/`[InlineData]`, `[TestCase]`, `[DataRow]`). A parameterized test is not logic.
- No shared mutable fixtures. Build fixtures inside each test or in a fresh setup method/constructor (xUnit creates a new class instance per test).
- Snapshot tests (e.g., Verify) for rendered/serialized output only, never for logic.
- Do not test the framework or the library. Test your code.
- A test changed to make it pass, without a change in required behaviour, is a
  bug. Report it.
