<a id="tests"></a>
# Tests

This guide defines language-neutral testing expectations and patterns.
For Python-specific commands and examples, see the
[Python testing guide](tests-python.md).

<a id="core-testing-principles"></a>
## Core Testing Principles

- Test observable behavior through public contracts, not private structure.
- Prefer dependency injection and explicit interfaces over global state
  mutation.
- Keep tests deterministic and isolated from external mutable systems.
- Design tests to run quickly in normal development loops.
- Target comprehensive line and branch coverage where practical.
- Align tests with capability contracts so they remain stable when internal
  organization changes.

<a id="smallest-sufficient-test"></a>
## Smallest Sufficient Test

Default to focused unit tests of observable behavior. Inject dependencies explicitly and substitute small fakes or contract-level mocks for external I/O, clocks, and process boundaries when the real implementation is not what the test needs to verify.

Reserve integration and smoke tests for behavior that cannot be verified at a smaller scope, such as real OS, protocol, or component interoperability. Avoid mocks that assert incidental call order or private implementation details. Ordering that a contract itself promises is observable behavior and may be asserted; incidental call sequences may not.

<a id="integration-smoke-justification"></a>
### Integration and Smoke Test Justification

Each integration or smoke test names the contract it verifies, the material consequence of regression, and why a smaller test cannot verify the behavior.

<a id="readiness-without-wall-time"></a>
## Readiness Without Wall Time

Never use elapsed wall time as evidence of readiness, ordering, or non-occurrence. A supervisor reporting a service active does not mean the service accepts operations; an elapsed sleep does not mean work completed.

Synchronize on the actual condition instead: prefer a handshake the dependency signals, a barrier both sides observe, or a bounded poll of the actual condition. A timeout bounds how long to wait — it never constitutes success, and an expired poll is a failed test. Test deadline logic with a controlled clock, not with real sleeps.

<a id="public-contracts-and-internal-visibility"></a>
## Public Contracts and Internal Visibility

Prefer tests that exercise the same surface callers use in production:

- Call public APIs, CLI entry points, library exports, and other observable
  interfaces.
- Assert on return values, errors, side effects, and externally visible
  state rather than private helpers or module layout.
- When behavior is hard to reach through the public surface, treat that as a
  design signal first. Introduce a narrow dependency-injection seam or
  reconsider the boundary before reaching for test-only access.

Do not distort the product API for coverage:

- Do not widen internal visibility, export test-only helpers, or add
  documentation-hidden public escape hatches merely so tests can reach
  implementation details.
- Do not restructure modules solely to make private names importable from
  external test packages when a cleaner seam would preserve the intended
  boundary.

Narrow exceptions remain valid:

- Genuinely private algorithms may need focused unit tests when no public
  path exercises the same behavior and widening the API would leak
  implementation surface.
- Such exceptions should stay small, local, and justified. Prefer a clean
  injection point over permanent visibility changes.
- Language-specific overlays describe how to express these exceptions
  without turning them into a convenience default. See the
  [Rust development guide](practices-rust.md#testing) for Rust
  `#[cfg(test)]` policy.

<a id="anti-patterns-to-avoid"></a>
## Anti-Patterns to Avoid

- **Testing against live external services**: Use test doubles for network,
  cloud, and other remote dependencies.
- **Over-mocking internal logic**: Excessive mocking can hide real
  integration and contract failures.
- **API distortion for tests**: Widening visibility or exporting test-only
  helpers solely to reach internals couples tests to private structure and
  grows unintended public surface.
- **Hidden global coupling**: Tests should not rely on implicit ordering,
  process-global state, or residue from previous tests.
- **Broad exception suppression**: Avoid swallowing failures in tests. Keep
  assertions specific and explicit.

<a id="test-organization"></a>
## Test Organization

Use a predictable test layout with clear ownership and purpose:

```text
tests/
├── README.md          # Project-specific conventions and numbering notes
├── data/              # Fixtures, snapshots, mock payloads
├── unit/              # Fast unit tests around public contracts
├── integration/       # Multi-component and boundary tests
└── smoke/             # High-value, end-to-end sanity checks
```

Recommendations:

- Group tests by public capability rather than private source structure where
  possible.
- Keep naming stable and descriptive.
- If your project uses numbered test naming, document the numbering scheme in
  `tests/README.md` and keep it current.

<a id="test-data-and-fixtures"></a>
## Test Data and Fixtures

- Store reusable fixtures under `tests/data/` with topic-based subdirectories.
- Prefer minimal fixtures scoped to the test purpose.
- Keep snapshot and artifact fixtures reviewable and intentionally versioned.
- Use generated data for high-cardinality cases when static fixtures become
  difficult to maintain.

<a id="validation-workflow"></a>
## Validation Workflow

1. During development, run the fastest relevant tests continuously.
2. Before commit, run language-specific quality checks and targeted test suites.
3. Before pull request, run the comprehensive project validation suite.

Use stack-specific overlays for command wrappers and tooling conventions.

<a id="coverage-strategy"></a>
## Coverage Strategy

- Treat coverage as a quality signal, not a substitute for thoughtful test
  design.
- Cover normal behavior, error behavior, and boundary behavior.
- For branches covering supported platforms you cannot test locally, arrange
  affected-platform validation or record a blocker — do not claim the branch
  exempt. Genuinely unsupported or explicitly out-of-scope platforms are
  exempt.
- Use exclusion pragmas only as a last resort and document why they are needed.

<a id="troubleshooting-approach"></a>
## Troubleshooting Approach

When tests are hard to write or unstable:

1. Reassess interface boundaries and dependency injection points.
2. Replace implicit dependencies with explicit constructor/function parameters.
3. Reduce fixture complexity and isolate the failing scenario.
4. Prefer small, composable tests over broad multi-concern tests.
5. Capture the rationale for unavoidable compromises in `tests/README.md`.

<a id="language-specific-overlays"></a>
## Language-Specific Overlays

- [Python testing guide](tests-python.md) - Python-specific test patterns and
  commands.
- [Rust development guide](practices-rust.md#testing) - Rust test layout and
  `#[cfg(test)]` boundaries.
