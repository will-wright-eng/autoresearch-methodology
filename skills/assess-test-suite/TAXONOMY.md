# Test taxonomy

Definitions this skill classifies tests with. Every test gets one value on each of two axes, **scope** and **oracle**, plus **health tags**. The axes are independent: "property" is not a kind of "unit", and an E2E test can use any oracle.

The value ranking at the end follows [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/). That article describes one team's practice, not an industry standard; report it as such.

## Unit of classification

Classify per **test file** when its cases share scope and oracle, and per **test case** when they don't (a file that mixes example cases with one property case is split). Record the case count for each classification so the matrix can be weighted by count.

## Axis 1: scope — what actually runs

Decide by what the test executes, never by the directory it sits in or what it is called. A file in `tests/e2e/` that mocks the database is not E2E.

| Scope | Definition | Decisive test |
| --- | --- | --- |
| **Unit** | Exercises one module (function, class, component) in-process. Every collaborator outside that module is either pure in-process code or a test double. No real I/O: no network, database, subprocess, browser, or filesystem beyond a temp dir. | Passes with the network off and no services running, and a failure points at one module. |
| **Integration** | Exercises two or more of the project's modules together, or one module against a real dependency (a database in a container, a real filesystem, an HTTP server, a subprocess), without driving the assembled system through its user-facing interface. | Needs a real dependency or several real modules, but either the system is not assembled as in production or it is entered somewhere other than the user's interface. |
| **E2E** | Drives the assembled system through the interface its user uses — a browser over CDP or WebDriver, a mobile simulator, the CLI binary, the public HTTP API — and asserts on what that user can observe: the rendered page, stdout and exit code, files written, the API response and state readable back through the API. The article: tests that "describe real user flows", where "either the whole feature works or it doesn't". | All three hold: production assembly (real app factory, real wiring), the user-facing interface, and no test doubles for the project's own modules. |

Boundary rules:

- **Doubles at the edge.** An E2E test may stub a third party at the network edge (a payment provider's sandbox, a recorded HTTP fixture for an external API) and stay E2E. Tag it `doubles:edge`. A double for any of the project's own modules makes it integration.
- **In-process transport.** A framework test client (`TestClient`, `supertest`, `httptest`, Rails request specs) or calling the CLI's `main()` in-process counts as E2E when the other two conditions hold — for an API product the HTTP API is the user interface. Tag it `transport:in-process`, since it skips server boot and can miss startup and config failures.
- **Libraries.** For a library, the user is the calling program and the interface is the public API. A test that imports only public exports of the built package, with real dependencies and no doubles for the library's own modules, is E2E.
- **Smoke tests** — boot the system and check it is alive — are E2E with a trivial oracle. Tag them `smoke`. They are the article's "verify skill" in test form: valuable as a harness, thin as coverage.
- **Contract tests** (Pact and similar) are integration: they check one side of an interface against a recorded agreement, not a running counterpart.
- **Component tests** that render a UI component in jsdom or a headless renderer are unit when collaborators are doubled, integration when they render real children against real stores or services. They are never E2E: no real browser, no assembled app.

## Axis 2: oracle — where the expected answer comes from

The article's value argument turns on this axis: a test is only as trustworthy as its source of truth. Classify by the assertion, not the setup.

| Oracle | Definition | Signals |
| --- | --- | --- |
| **Interaction** | Asserts which calls the code made on test doubles — call counts, arguments, call order — rather than an output or a state change. The expected answer is the implementation itself. | `assert_called_with`, `toHaveBeenCalledWith`, `verify(mock)`, `EXPECT_CALL`, `gomock` expectations, `sinon.assert.calledWith`. A test whose only assertions are these. |
| **Example** | Asserts a specific output or state for a specific input, both written by the test's author. Table-driven tests are examples: the author still chose every row. | Literal expected values; `assertEqual(f(2), 4)`; parametrized cases with hand-written expectations. |
| **Snapshot** | Asserts the output equals one recorded earlier from the system itself. The oracle is the system's past self, at whatever moment the snapshot was last accepted. | `toMatchSnapshot`, `toMatchInlineSnapshot`, `syrupy`, `insta`, ApprovalTests, golden files compared byte-for-byte, `-u` / `--snapshot-update` in scripts. |
| **Property** | Asserts a statement over inputs **generated** by a library, not chosen by the author. Kinds the article names: round-trip ("if you encode X then decode it back, you get X"), invariant ("account balance can never become negative"), idempotency (twice has the same effect as once), and equivalence (optimized code matches "naive but correct code" written as a test model). | fast-check, Hypothesis, proptest, quickcheck, jqwik, rapid, gopter, `testing/quick`, ScalaCheck, FsCheck. Fuzz targets with an assertion (`go test -fuzz`, cargo-fuzz, Atheris, Jazzer); a crash-only fuzz target is a property with the invariant "does not crash" — tag it `weak`. |
| **Differential** | Runs two implementations — the old system and the new one — on the same inputs at test time and compares their outputs, normalizing irrelevant differences (whitespace, ordering, timestamps) and allowing a reviewed list of approved differences. Inputs are random or sampled from production. "The old system is the oracle." | Both implementations imported or invoked in one test; shadow-traffic or replay harnesses; a normalization step and an allowlist of known differences. |

Boundary rules:

- **Equivalence property vs differential.** A reference written only for the test is a property (equivalence). A reference that is, or was, the production implementation is differential.
- **Snapshot vs differential.** A snapshot is a degenerate differential: fixed inputs, an oracle frozen at record time, and an update flag that accepts any change. Tag `snapshot:unreviewed` when updates are routinely bulk-accepted (commits that touch only snapshot files, `-u` in a convenience script).
- **Mixed assertions.** A test with both interaction and example assertions is example if at least one assertion checks an output or state the user of the module would see; interaction only if every assertion is about calls.
- **Tautology.** A test asserting that a double returns what it was configured to return checks nothing. Classify it as interaction and tag it `tautological`.

## Health tags

Tags record whether a test works as a feedback loop for an agent. They come from evidence, not from reading intent into names.

| Tag | Evidence that sets it |
| --- | --- |
| `doubles:none` / `doubles:edge` / `doubles:internal` | What the test replaces. `internal` = any double for the project's own code; record the count. |
| `flaky` | CI history: a failure then a success on the same commit, or `run_attempt > 1` that passed. Static: retry decorators or config (`@pytest.mark.flaky`, `pytest-rerunfailures`, `jest.retryTimes`, Playwright `retries:`), fixed sleeps (`time.sleep`, `waitForTimeout`, `Thread.sleep`), skip or quarantine markers that mention flakiness. Static evidence alone tags `flaky?`. |
| `slow` | Too slow for the stage it runs in: noticeably slower than the rest of its suite, or heavy enough (browser, simulator, full app boot) that it belongs before commit or in CI rather than after every edit. |
| `skipped` | Unconditionally skipped, or skipped on a condition that is always true in CI. Record the stated reason, if any. |
| `cannot-fail` | It runs, but its failure cannot fail the build: `continue-on-error: true`, `\|\| true`, an exit code swallowed by a wrapper script, a job not listed as required. |
| `not-agent-runnable` | Running it needs secrets, a manual step, or setup that no script or document in the repo states. |
| `?` | Not classifiable from what you read. List it; never guess. |

## Value tiers

How the proposal ranks investment. Health overrides tier: a flaky test is tier 4 whatever its scope and oracle, because flaky tests make the agent "run them again rather than fixing the failing code."

| Tier | Which tests | Why, from the article |
| --- | --- | --- |
| **1 — invest** | E2E with an example, property or differential oracle covering a feature-map flow · property at any scope · differential where an old system exists | E2E tests are "difficult to fool" and have "definitive done criteria"; property tests find "edge cases that aren't created with the same bias as the agent that created the original code"; differential tests make the old system the oracle in migrations. |
| **2 — keep** | Integration with an example or property oracle · reviewed snapshots | Real collaborators catch wiring failures units miss, but the author still wrote the expectation. |
| **3 — keep cheap, don't grow** | Unit with an example oracle · E2E smoke | "Faster and less flaky", the inner loop's fuel — but "it's possible to pass them and still break the feature." Keep them; don't count them as evidence a feature works. |
| **4 — fix or prune** | Anything `flaky`, `cannot-fail`, or `tautological` · interaction-only tests · unreviewed snapshots | They either check nothing, check the implementation instead of the behavior, or teach the agent to retry. Prune only after the behavior they guarded is covered at a higher tier, and record why each was removed. |

The article's headline rule sets the tie-break: "If you have to focus on one test type, pick end-to-end."

## Classification signals by ecosystem

Signals are leads, not verdicts — read the test before recording a classification, and record the `path:line` that decided it.

| Ecosystem | E2E drivers | Real-dependency (integration) | Doubles | Property | Snapshot |
| --- | --- | --- | --- | --- | --- |
| JS / TS | Playwright, Cypress, Puppeteer, WebdriverIO, Detox, `execa` on the built CLI | testcontainers, `supertest` with a real DB, msw only at the edge | `jest.mock`, `vi.mock`, sinon, `jest.fn` | fast-check, `@fast-check/vitest`, `@fast-check/jest` | `toMatchSnapshot`, `__snapshots__/` |
| Python | Playwright, Selenium, `subprocess` on the entry point, `CliRunner` on the real app | testcontainers, `pytest-postgresql`, docker compose in CI | `unittest.mock`, `pytest-mock`, `responses` | Hypothesis (`@given`), Atheris | syrupy, `pytest-snapshot`, ApprovalTests |
| Go | chromedp, rod, `exec.Command` on the built binary, `httptest` against the real router | testcontainers-go, dockertest | gomock, mockery, hand-written fakes for project interfaces | `testing/quick`, rapid, gopter, `go test -fuzz` | goldie, `testdata/*.golden` |
| Rust | fantoccini, thirtyfour, `assert_cmd` | testcontainers-rs, sqlx test DBs | mockall | proptest, quickcheck, cargo-fuzz | insta |
| JVM | Selenium, Playwright for Java, REST Assured on a booted app | Testcontainers, `@SpringBootTest` with real DB | Mockito, MockK | jqwik, junit-quickcheck, ScalaCheck | ApprovalTests, Selfie |
| Ruby | Capybara with a real browser driver | real DB via `DatabaseCleaner` | rspec-mocks, mocha | rantly, PropCheck | rspec-snapshot |
| Mobile | XCUITest, Espresso, Maestro, Appium | — | — | SwiftCheck | swift-snapshot-testing, Paparazzi |
