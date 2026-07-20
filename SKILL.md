---
name: pyo3-coding
description: Plan, implement, review, debug, test, migrate, package, and optimize Rust/Python integrations built with PyO3. Use when Codex works on PyO3 extension modules or embedded Python, including Cargo and pyproject configuration, pymodule, pyfunction, pyclass, Python object ownership and conversions, exception mapping, async, concurrency and free-threaded Python, abi3 or abi3t packaging, type stubs, performance, or version upgrades.
---

# PyO3 Coding

Use a version-aware workflow to design and change PyO3 projects. Treat the rules below as PyO3 0.29 defaults, distilled from the 0.29 user guide. Let the target project's pinned PyO3 version, supported interpreters, existing architecture, and public Python API override these defaults.

## Follow the workflow

1. Ground the task in the project.
   - Read `Cargo.toml`, `Cargo.lock`, `pyproject.toml`, build scripts, CI configuration, Rust tests, and Python tests before proposing changes.
   - Record the exact PyO3 version, Rust MSRV, Python version range, implementation targets, enabled features, crate types, package/import names, and build backend.
   - Classify the project as a Python extension module, an application embedding Python, a Rust library exposing optional Python bindings, or a mixture.
   - Identify the existing public Python contract: module path, signatures, classes, exceptions, typing, thread behavior, and wheel compatibility.
2. Resolve version compatibility before selecting APIs.
   - Use the matching PyO3 API documentation and migration sections when the project is not on 0.29.
   - Prefer official PyO3 guide and `docs.rs/pyo3/<version>` sources. Do not copy current syntax into an older project without checking availability.
   - Distinguish migration edits from feature work and keep compatibility shims explicit.
3. Design both sides of the boundary.
   - Specify the Python-facing API independently from the internal Rust API.
   - Decide ownership, conversion, exception, concurrency, and cancellation behavior at every boundary.
   - Minimize Python interaction around core Rust logic; keep business logic usable and testable without Python where practical.
4. Implement the smallest coherent change.
   - Follow the project's module-registration style, build system, feature policy, and naming conventions.
   - Preserve unrelated code and avoid broad dependency or ABI changes unless the task requires them.
   - Never add `unsafe` merely to bypass a PyO3 lifetime, thread-safety, or borrow error. State and test every required unsafe invariant.
5. Verify from Rust and Python.
   - Run existing project checks first, then add focused checks for the changed boundary.
   - Validate the built extension or embedded interpreter, not only Rust compilation.
   - Report skipped interpreter, platform, ABI, or free-threading coverage.

When asked only to plan, stop after a decision-complete plan. Name the affected public Python interface, Rust components, ownership model, failure behavior, compatibility impact, and exact verification scenarios. When asked to implement, continue through focused validation.

## Choose the project shape

| Need | Default approach |
| --- | --- |
| Import Rust from Python | Build a `cdylib`, declare a `#[pymodule]`, and normally use Maturin |
| Call Python from a Rust process | Embed Python and attach each participating thread before using the runtime |
| Keep a Python object in a Rust struct or across attachment scopes | Store `Py<T>` |
| Use a Python object while attached | Prefer `Bound<'py, T>` |
| Represent a short-lived borrowed Python reference | Use `Borrowed<'a, 'py, T>` only where its extra borrowing lifetime helps |
| Run long or parallel Rust work without Python | Move Rust-owned inputs out of the Python boundary and call `Python::detach` |
| Support many GIL-enabled Python versions with one wheel | Evaluate `abi3` and choose an explicit minimum Python feature |
| Support the stable free-threaded ABI | Evaluate `abi3t`; it starts with Python 3.15 |
| Bridge Rust futures to Python | Choose native experimental async deliberately or an ecosystem runtime bridge |

For a typical extension module, keep the Cargo library name, Python import name, and `#[pymodule]` name aligned unless packaging explicitly remaps them. Use `crate-type = ["cdylib"]`; add `rlib` only when the Rust crate must also be linked as Rust code. Prefer the repository's existing packaging backend, with Maturin as the default for a new project.

## Use modern object and runtime APIs

- Prefer `Bound<'py, T>` for Python objects used inside an attachment scope. It exposes the complete API and carries owned Python reference semantics tied to `'py`.
- Use `Py<T>` for lifetime-independent storage and transfer. Bind it with `bind(py)` or consume it with `into_bound(py)` before accessing Python APIs; return to lifetime-independent storage with `as_unbound()` or `unbind()` as ownership requires.
- Use `Borrowed<'a, 'py, T>` for borrowed inputs and low-level conversion implementations. Convert it intentionally rather than extending its borrow accidentally.
- Treat `Python<'py>` as proof that the current thread is attached to the interpreter. Do not treat it as proof that no other thread can access Python; that assumption is false on free-threaded builds.
- Use `Python::attach` and `Python::detach` in 0.29-era code. Recognize `with_gil` and `allow_threads` as pre-0.26 names during migration.
- Use `Py<PyAny>` instead of the deprecated `PyObject` alias.
- Use `cast`, `cast_into`, and their checked or explicitly unsafe variants in current code. Recognize `downcast` as pre-0.27 terminology.
- Never send a `Python<'py>` token or a `Bound<'py, T>` to another OS thread. Send Rust-owned values or suitable `Py<T>` handles and attach in each worker that needs Python.
- Avoid holding Python or `#[pyclass]` borrows across callbacks into Python, blocking operations, `.await`, or code that can re-enter the same object.

## Design modules, functions, and classes

### Modules and functions

- Prefer declarative `#[pymodule] mod name { ... }` registration for new 0.29 code; preserve procedural registration when extending an existing project that relies on it.
- Expose Rust functions with `#[pyfunction]` and register them in the module. Use `#[pyo3(name = "...")]` only when the Python name should differ.
- Declare Python call semantics with `#[pyo3(signature = (...))]`, including defaults, positional-only `/`, keyword-only `*`, variadic arguments, and keyword arguments where required.
- Prefer generated signatures and documentation. Override `text_signature` only when introspection cannot describe the intended call contract.
- Accept `Python<'py>` or a bound object only when the function actually needs Python APIs or must return a bound Python object.
- Return ordinary Rust values when built-in `IntoPyObject` conversion is sufficient.

### Classes

- Expose concrete, lifetime-free, nongeneric structs or enums with `#[pyclass]`; place Python methods in `#[pymethods]` blocks.
- Add `#[new]` only when Python should construct instances. Return `PyResult<Self>` when construction can fail.
- Use getters and setters deliberately. Remember that a generated getter may clone its Rust field to produce a Python value.
- Implement supported Python special methods directly in `#[pymethods]`. Follow Python's return and error semantics for comparisons, iteration, numeric operations, hashing, and callability.
- Keep Python-visible mutable state thread-safe. Prefer atomics or locks for genuinely concurrent state and keep critical sections small.
- Use `PyRef` and `PyRefMut`, or bound borrow APIs, for runtime-checked access to `#[pyclass]` data. Treat `Already borrowed` as a design signal, not an error to suppress.
- Use `#[pyclass(unsendable)]` only when the deployment model permits its runtime thread restriction and tests cover access from the intended threads.

## Convert values and map failures

- Use the built-in conversion table before writing custom glue. Prefer concrete Rust types in Python-facing signatures when their accepted Python inputs match the API contract.
- Extract Python values through `extract()` and `FromPyObject`. In 0.27 and later, account for both input and Python lifetimes and the `Borrowed` input used by manual implementations.
- Convert Rust values with `IntoPyObject` and optionally `IntoPyObjectRef`. Treat `IntoPy` and `ToPyObject` as legacy APIs when migrating older code.
- Derive conversion traits for straightforward structs and enums. Use field attributes such as item, attribute, transparent, and renamed keys only to match an intentional Python shape.
- Prefer explicit casts when an API requires a concrete Python type. Avoid repeated failed `extract()` calls for type dispatch when checked casts can express the same logic more cheaply.
- Return `PyResult<T>` for Python exceptions. Choose a specific exception such as `PyValueError`, `PyTypeError`, `PyKeyError`, or `PyRuntimeError` based on Python semantics.
- Preserve useful third-party Rust error information. Use an available `From<E> for PyErr`, a local newtype plus `From`, or a focused `map_err`; respect Rust orphan rules.
- Never let expected user input failures become Rust panics. Translate them to stable Python exceptions and test the exception type and message contract.

## Handle concurrency and free-threaded Python

- Assume a 0.28-or-newer `#[pymodule]` advertises free-threading support by default. Audit unsafe code, global state, FFI calls, callbacks, and interior mutability before relying on that default.
- Set `gil_used = true` only as an explicit compatibility opt-out when the module still relies on GIL serialization. Note that importing it on free-threaded Python can re-enable the GIL and emit a warning.
- Call `detach` around long-running Rust work that does not access Python, and before waiting for workers that may attach to Python. This prevents GIL deadlocks and free-threaded stop-the-world hangs.
- Move or copy all needed Python data into Rust-owned values before detaching when practical. Reattach only for the smallest section that requires the Python runtime.
- Add synchronization for mutable `#[pyclass]` state that Python threads can access concurrently. Runtime borrow checking alone can raise `RuntimeError: Already borrowed` and is not a substitute for intended concurrency semantics.
- Use `PyOnceLock` for Python-dependent one-time initialization. When retaining standard locks, use PyO3's `OnceExt`, `OnceLockExt`, or `MutexExt` operations where blocking while attached could deadlock.
- Test both GIL-enabled and free-threaded interpreters when the package claims both. Include concurrent mutation, initialization races, callbacks, worker shutdown, and forced interleavings relevant to the change.
- Treat Python 3.14 free-threaded wheels as version-specific. Evaluate `abi3t` only for Python 3.15 or newer, and keep `abi3` and `abi3t` policy explicit in build matrices.

## Treat async as an architecture choice

- Recognize PyO3's native async support as experimental and gate it with the correct project feature. Consider `pyo3-async-runtimes` or the project's existing bridge when runtime integration is important.
- Require a Python-exposed Rust future to be `Send + 'static`. Do not capture `Bound<'py, T>` or return lifetime-bound objects from such a future; convert to Rust-owned data or `Py<T>` first.
- Prefer `&self` over `&mut self` on async methods. An exclusive receiver remains borrowed across yield points and can cause runtime borrow failures.
- Specify Python event-loop requirements, cancellation behavior, Rust task cleanup, exception propagation, and interpreter shutdown behavior.
- Test successful completion, Rust errors, Python cancellation, dropped awaitables, and re-entry into the same Python class.

## Build, package, type, and optimize

- For extension development, use the project's virtual environment and normal build command, commonly `maturin develop`, before importing from Python. Rebuild after Rust changes unless an import hook is configured.
- For embedding, initialize Python deliberately when required by the selected feature and deployment model. Do not assume `Python::attach` initializes an interpreter unless `auto-initialize` is enabled.
- Choose features narrowly. Do not test with `--all-features` when ABI, interpreter, or experimental features are mutually exclusive or change the supported surface.
- Use `PYO3_PYTHON` or the project's configuration mechanism to select the build interpreter. Account for cross-compilation metadata and linker behavior rather than assuming the host interpreter is the target.
- Define the supported Python floor explicitly. For `abi3` or `abi3t`, align Cargo features, wheel tags, CI interpreters, and packaging metadata.
- Generate or maintain `.pyi` stubs when the project exposes a typed Python API. Verify names, overloads, optional values, constructors, exceptions, and package exports with the Python implementation.
- Optimize only after measuring the actual boundary. Prefer concrete types, minimize conversions and repeated attachment checks, pass Rust tuples to calls when vectorcall applies, and detach CPU-heavy Rust work.
- Preserve correctness under the reference-pool configuration and interpreter shutdown. Avoid dropping Python-owned values in contexts where the runtime cannot safely process them.

## Validate proportionately

Start with commands already used by the repository. Select from the following only when applicable:

```text
cargo fmt --check
cargo check <project feature selection>
cargo clippy <project targets and feature selection>
cargo test <project feature selection>
maturin develop
python -m pytest
maturin build
```

Cover these layers:

- Compile the affected Rust targets under the intended PyO3 and Cargo features.
- Exercise imports, module contents, function signatures, defaults, return values, class construction, properties, special methods, and exception types from Python.
- Run Rust unit tests for Python-independent logic and integration tests for boundary behavior.
- Inspect generated signatures or stubs with Python tooling when the public interface changes.
- Test the minimum and maximum supported Python versions, plus PyPy or GraalPy only when claimed.
- Test GIL-enabled and free-threaded builds when claimed; test `abi3` or `abi3t` wheels by building and importing the artifact under compatible interpreters.
- Test thread and async failure paths with timeouts so a deadlock becomes a bounded failure.
- Benchmark before and after performance changes using representative Python call patterns.

Do not claim coverage from a Rust-only build when Python loading or packaging changed. State environment limitations and the untested matrix entries in the handoff.

## Produce decision-complete plans

For `/plan` or an equivalent planning request, include:

1. Current state and compatibility constraints, including exact PyO3 and interpreter versions.
2. Intended Python API and any compatibility or typing changes.
3. Rust implementation structure and registration path.
4. Ownership, lifetime, conversion, error, concurrency, and async decisions that apply.
5. Cargo, packaging, ABI, or feature changes.
6. Exact Rust and Python test scenarios, including matrix coverage.
7. Migration, rollout, and unresolved external constraints.

Resolve choices before handing off the plan. Do not leave the implementer to choose between object types, error mappings, build modes, free-threading policy, or public API shapes.

## Avoid recurring failures

- Do not use `with_gil`, `allow_threads`, `PyObject`, `downcast`, `IntoPy`, or `ToPyObject` as current 0.29 defaults.
- Do not assume the GIL makes unsafe code, globals, or mutable Python classes thread-safe.
- Do not hold `Bound`, `PyRefMut`, mutex guards, or other exclusive borrows across Python callbacks, blocking waits, or `.await` without a reviewed reason.
- Do not mismatch the Cargo library name, `#[pymodule]` name, package name, and Python import path.
- Do not expose Rust panics as normal Python input validation.
- Do not enable ABI or experimental features without testing their restricted APIs and wheel consequences.
- Do not validate an extension solely with `cargo test`; build it and import it from Python.
- Do not apply the 0.29 guide mechanically to another PyO3 version. Verify the matching API and migration path first.
