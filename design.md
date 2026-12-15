# L0 SAT Code Solver
## Master Architecture and Technical Specification

**Specification ID:** SCS-MASTER-001  
**Version:** 0.1.0  
**Status:** Foundational Architecture  
**Implementation Language:** tether
**Primary Technology:** Native SAT solving  
**Architecture:** SAT-centric, parallel, incremental, hybrid execution reasoning
**analyses:** C++ 23 
---

# 1. Project Definition

## 1.1 Purpose

SCS (SAT Code Solver) is a SAT-based program reasoning system designed to discover bugs, optimization opportunities, and security vulnerabilities directly from existing source code.

SCS translates program behavior into Boolean constraints and uses a custom-built SAT solver to reason about that behavior.

The SAT engine is the central computational component of the system.

SCS is not:
- A conventional static analyzer.
- A compiler.
- A symbolic execution engine with a SAT backend.
- A hole-filling engine.
- A general-purpose theorem prover.
- A conventional model checker.
- A collection of unrelated analysis tools.

Its fundamental operation is:

**Existing Source Code → Program Semantics → Logical Constraints → SAT Solving → Discoveries and Proof Evidence**

The system must be capable of asking questions about entire functions, interacting functions, memory states, execution paths, and program behavior under specified conditions.

## 1.2 Primary objectives

SCS has three primary operating domains.

### A. Bug discovery

Discover executions that violate program correctness or safety properties.

Examples:
- Integer overflow.
- Invalid memory access.
- Division by zero.
- Invalid pointer operations.
- Unreachable or contradictory conditions.
- Incorrect boundary handling.
- Unexpected state transitions.
- Violated assertions.
- Violated function contracts.
- Incorrect results relative to specified behavior.
- Resource-limit violations.

### B. Optimization discovery

Discover less expensive implementations that preserve the original program's semantics.

Examples:
- Redundant operations.
- Unnecessary memory accesses.
- Equivalent arithmetic expressions.
- Redundant branches.
- Opportunities to simplify control flow.
- Equivalent instruction sequences.
- Opportunities to reduce register pressure.
- Equivalent implementations with lower computational cost.

Correctness is established through equivalence checking, not test coverage.

### C. Security discovery

Discover executions that violate security properties.

Examples:
- Unauthorized memory access.
- Privilege violations.
- Invalid authorization conditions.
- Secret information reaching public outputs.
- Unsafe state transitions.
- Input-controlled security bypasses.
- Incorrect trust-boundary enforcement.
- Confidentiality and integrity violations.

All three domains must use the same semantic representation and underlying SAT infrastructure.

## 1.3 Foundational design principles

1. SAT is the primary reasoning engine.
2. Existing programs are the objects being analyzed.
3. Program semantics must be represented accurately.
4. Boolean and bit-vector reasoning are foundational.
5. The engine must support incremental solving.
6. Parallel solving is a fundamental architectural feature.
7. Optimization must preserve mathematical equivalence.
8. Results must distinguish bounded discoveries from unrestricted proofs.
9. Unsupported semantics must be identified explicitly.
10. Correctness takes priority over performance.
11. Performance improvements must be measurable.
12. Every significant result must preserve its source and semantic provenance.

---

# 2. Foundational Configuration

| Property | Decision |
|---|---|
| Project name | SCS |
| Implementation language | C++23 |
| Initial input language | C++23 |
| Frontend infrastructure | Clang integration |
| SAT engine | Native custom implementation |
| Primary SAT algorithm | CDCL |
| Reasoning architecture | Hybrid bounded and induction-based |
| Optimization approach | Equivalence-based |
| Parallelism | Parallel from initial implementation |
| Primary formula format | CNF |
| Intermediate constraints | Boolean and bit-vector expressions |
| Memory model | Explicit finite-state memory representation |
| Incremental solving | Required |
| Proof logging | Required |
| Independent verification | Required |
| Primary output | Findings, counterexamples, equivalence evidence |

External SAT solvers must not be production dependencies for the primary reasoning engine.

External solvers may be used for differential testing and benchmarking during development.

---

# 3. Overall System Architecture

SCS is composed of interconnected subsystems.

## 3.1 Architecture overview

```text
                         SCS
                          |
             +------------+------------+
             |                         |
        C++23 Frontend           Project Configuration
             |                         |
             +------------+------------+
                          |
                Program Representation
                          |
                 Semantic Representation
                          |
                Constraint Construction
                          |
              Intermediate Constraint IR
                          |
                 Boolean Encoding
                          |
                    CNF Formula
                          |
                 Incremental Manager
                          |
                  Native SAT Engine
                          |
             +------------+------------+
             |            |            |
          Bug Query   Optimization   Security Query
                         Query
             |            |            |
             +------------+------------+
                          |
               Result Reconstruction
                          |
             +------------+------------+
             |            |            |
        Counterexamples  Equivalent   Security
                         Candidates   Findings
             |            |            |
             +------------+------------+
                          |
                Proof and Verification
```

The SAT engine must remain independent of the three discovery domains.

Each domain formulates questions and interprets the results of SAT queries.

No discovery domain should implement its own replacement for the underlying SAT engine.

## 3.2 Major subsystems

The system contains the following major subsystems:

1. C++23 frontend.
2. Program representation.
3. Semantic representation.
4. Constraint construction.
5. Boolean and bit-vector encoding.
6. CNF generation.
7. Native SAT solver.
8. Parallel solving coordinator.
9. Incremental formula manager.
10. Bounded execution reasoning.
11. Induction-based reasoning.
12. Bug discovery.
13. Equivalence-based optimization.
14. Security discovery.
15. Counterexample reconstruction.
16. Proof generation and verification.
17. Benchmarking and performance infrastructure.

---

# 4. C++23 Frontend

## 4.1 Purpose

The frontend converts C++23 source programs into structured representations that SCS can reason about.

It is not responsible for discovering bugs or optimizing programs independently.

Its purpose is to interpret the input language accurately enough to construct program semantics.

## 4.2 Frontend implementation

SCS should integrate with Clang's frontend infrastructure.

Clang provides:
- C++ parsing.
- Type checking.
- Name resolution.
- Template processing.
- Overload resolution.
- Language-level expression information.
- Source locations.
- Preprocessor handling.

SCS must implement its own semantic representation and constraint-generation infrastructure.

LLVM optimization passes must not become the foundation of SCS's reasoning architecture.

The system reasons about program semantics, not merely the output of an optimizing compiler.

## 4.3 Input configuration

Every analyzed program must have an associated semantic configuration.

It includes:
- C++ language version.
- Target architecture.
- ABI.
- Integer widths.
- Endianness.
- Floating-point configuration.
- Relevant compiler options.
- Preprocessor definitions.
- Standard library model.
- Relevant environment assumptions.

This is necessary because C++ behavior can depend on the implementation and target environment.

## 4.4 Initial language coverage

The frontend should progressively support:

- Fundamental types.
- Variables and declarations.
- Expressions.
- Arithmetic.
- Boolean expressions.
- Conditional statements.
- Loops.
- Functions.
- Recursion.
- References.
- Pointers.
- Arrays.
- Structures and classes.
- Constructors and destructors.
- Templates.
- Exceptions.
- Dynamic allocation.
- Standard library operations.
- Atomic operations.
- Concurrent execution.

Language support must be tracked through an explicit semantic coverage matrix.

Unsupported language constructs must not silently receive approximate semantics.

## 4.5 Source provenance

Every semantic operation must retain a connection to its originating source.

Provenance should include:
- Source file.
- Source range.
- Function.
- Expression.
- Statement.
- Relevant declaration.
- Template instantiation information.
- Frontend configuration.

This information is required for meaningful counterexample reconstruction and explanations.

---

# 5. Program and Semantic Representation

## 5.1 Purpose

SCS requires an internal representation that preserves the information necessary to construct logical constraints.

The frontend's AST alone should not serve as the entire reasoning representation.

SCS should construct a dedicated semantic representation.

This representation describes:
- Program values.
- Operations.
- Conditions.
- Control flow.
- Function boundaries.
- Memory state.
- Execution ordering.
- State transitions.
- Relevant environmental behavior.

## 5.2 Semantic representation requirements

The representation must support:

### Values
- Boolean values.
- Signed integers.
- Unsigned integers.
- Fixed-width bit-vectors.
- Floating-point values.
- Pointers.
- References.
- Aggregate values.
- Object identities.

### Operations
- Arithmetic.
- Comparisons.
- Bitwise operations.
- Logical operations.
- Shifts.
- Division and remainder.
- Memory reads.
- Memory writes.
- Allocation.
- Deallocation.
- Function calls.
- Returns.
- Exceptions.
- Conditional operations.

### Control flow
- Conditional branches.
- Loops.
- Switch statements.
- Function calls.
- Recursion.
- Early returns.
- Exception propagation.

### Memory behavior
- Allocations.
- Object lifetimes.
- Pointer relationships.
- Reads and writes.
- Aliasing.
- Address calculations.
- Bounds.
- Deallocation.
- Memory ownership information where available from language semantics.

## 5.3 Semantic fidelity

The representation must distinguish:

1. Defined behavior.
2. Undefined behavior.
3. Implementation-defined behavior.
4. Unspecified behavior.
5. Environment-dependent behavior.

Undefined behavior must not be treated as an ordinary deterministic operation.

SCS should model the conditions under which undefined behavior occurs and treat those conditions as potential bug findings.

For unspecified behavior, the model must account for the permitted possibilities.

For implementation-defined behavior, the selected implementation's documented behavior must be incorporated into the semantic configuration.

---

# 6. Constraint Architecture

## 6.1 Purpose

The constraint system translates semantic program representations into formulas that the native SAT engine can solve.

It must be independent of individual discovery domains.

## 6.2 Constraint intermediate representation

SCS must maintain an intermediate constraint representation before CNF generation.

This avoids immediately expanding every operation into potentially enormous Boolean formulas.

The representation must support:

- Boolean expressions.
- Bit-vector expressions.
- Constants.
- Comparisons.
- Arithmetic.
- Conditional expressions.
- Memory expressions.
- State transitions.
- Shared subexpressions.
- Execution conditions.

## 6.3 Boolean encoding

Boolean expressions must be represented directly.

Examples include:
- AND.
- OR.
- NOT.
- XOR.
- Implication.
- Equivalence.
- Conditional selection.

The encoding layer must support structurally efficient CNF generation.

## 6.4 Bit-vector encoding

Bit-vectors are foundational because C++ integer values have fixed-width representations.

Required operations include:
- Addition.
- Subtraction.
- Multiplication.
- Division.
- Remainder.
- Bitwise AND.
- Bitwise OR.
- Bitwise XOR.
- Bitwise NOT.
- Left shift.
- Right shift.
- Equality.
- Signed comparison.
- Unsigned comparison.
- Sign extension.
- Zero extension.
- Truncation.

All operations must respect their actual width and signedness.

Integer promotions and conversions must be modeled according to the supported C++ semantics.

## 6.5 Circuit generation

The encoding layer should use dedicated Boolean circuits.

Examples:
- Ripple-carry adders.
- Carry-lookahead adders.
- Prefix adders.
- Multiplication circuits.
- Division circuits.
- Comparators.
- Multiplexers.
- Conditional selectors.

The best encoding must be selected according to performance measurements and formula characteristics.

SCS should investigate multiple circuit implementations rather than assume one circuit is optimal for every workload.

## 6.6 CNF generation

CNF generation should use:
- Tseitin transformations.
- Structural hashing.
- Shared-subexpression elimination.
- Gate simplification.
- Constant propagation.
- Polarity-aware encoding where beneficial.
- Clause deduplication.
- Variable ordering and allocation policies.

Every generated constraint must retain provenance linking it to the semantic operation that produced it.

## 6.7 Encoding correctness

For every encoder, SCS must establish a documented relationship between the represented operation and its generated formula.

An encoding must not accidentally introduce additional behaviors or eliminate valid behaviors within its declared semantic scope.

Encoding correctness is separate from SAT solver correctness.

---

# 7. Memory Semantics

Memory modeling is one of the most important and difficult components of SCS.

## 7.1 Memory representation

SCS must model program memory as a collection of finite, represented state components.

The model must support:
- Memory regions.
- Objects.
- Addresses.
- Object sizes.
- Object identities.
- Allocation state.
- Object lifetime.
- Memory contents.
- Read operations.
- Write operations.
- Pointer relationships.
- Aliasing.
- Deallocation.

## 7.2 Memory queries

The constraint system should be capable of expressing conditions such as:

```text
Does this pointer refer to a valid object?

Can this access exceed an object's bounds?

Can this object be accessed after its lifetime?

Can two pointers refer to overlapping memory?

Can a write affect a different object than intended?

Can an invalid allocation state be reached?
```

These questions must become SAT constraints.

## 7.3 Memory encoding

The initial implementation should investigate:

- Address bit-vectors.
- Object-identity variables.
- Allocation-state variables.
- Memory-array representations.
- Read-selection circuits.
- Write-update circuits.
- Equality-based aliasing constraints.
- Bounds constraints.

Memory encoding must be designed around actual program workloads because naive representations can generate extremely large formulas.

## 7.4 Memory safety

SCS must distinguish:
- Spatial violations.
- Temporal violations.
- Invalid object access.
- Invalid lifetime operations.
- Invalid pointer arithmetic.
- Use-after-free.
- Double deallocation.
- Invalid deallocation.

Each finding must include the violated condition and its corresponding execution witness when available.

---

# 8. Hybrid Execution Reasoning

## 8.1 Purpose

SCS uses bounded execution reasoning and induction-based reasoning.

These are complementary approaches using the same underlying SAT engine.

This does not introduce a separate symbolic execution engine or a general-purpose model checker.

## 8.2 Bounded reasoning

Bounded reasoning encodes finite program executions.

Configurable execution dimensions include:

- Maximum execution depth.
- Maximum loop iterations.
- Maximum call depth.
- Maximum recursion depth.
- Memory limits.
- Number of concurrent execution steps.

The generated formula represents possible executions within the selected scope.

Branch conditions are represented as constraints, allowing the solver to reason about multiple possible paths in one formula.

SCS should avoid requiring a separate complete path-exploration engine.

## 8.3 Bounded result interpretation

A SAT result demonstrates a satisfying execution within the encoded scope.

An UNSAT result demonstrates that no satisfying execution exists within the encoded scope.

An UNSAT result under a bound does not establish that no violation exists in arbitrary longer executions.

## 8.4 Induction-based reasoning

SCS should support SAT-based induction.

For a property P and transition relation T:

### Base case

Determine whether an execution starting from an allowed initial state can violate P within the selected number of steps.

### Inductive step

Determine whether a state satisfying the required previous property conditions can transition into a state violating P.

For k-induction, the inductive step considers the required sequence of k preceding states and the next transition.

If both obligations are proven UNSAT under a sound semantic model and appropriate assumptions, the property is established for the modeled transition system.

## 8.5 Invariant support

The system should support:
- User-provided invariants.
- Contract-derived invariants.
- Candidate invariants generated from program expressions.
- SAT-based invariant validation.

Every invariant used in an unrestricted proof must itself have sufficient supporting evidence.

## 8.6 Hybrid reasoning policy

SCS should select between bounded and induction-based queries according to:
- Query type.
- Available properties.
- Program structure.
- Existing proof evidence.
- Configured resource budgets.

It must report precisely which reasoning method established each result.

---

# 9. Native SAT Engine

## 9.1 Purpose

The SAT engine is the central component of SCS.

It must be implemented natively in C++23.

Its primary algorithm is conflict-driven clause learning.

## 9.2 Core architecture

The solver consists of:

1. Formula storage.
2. Variable management.
3. Literal representation.
4. Clause database.
5. Assignment storage.
6. Decision levels.
7. Propagation.
8. Conflict analysis.
9. Learned clause generation.
10. Backtracking.
11. Variable selection.
12. Restart management.
13. Clause database reduction.
14. Incremental query support.
15. Proof logging.

## 9.3 CDCL implementation

Required capabilities:

- Conflict-driven clause learning.
- First Unique Implication Point analysis.
- Non-chronological backtracking.
- Unit propagation.
- Decision heuristics.
- Phase saving.
- Restarts.
- Learned clause management.
- Clause minimization.
- Assumption literals.
- Incremental solving.

## 9.4 Unit propagation

SCS should implement two-watched-literal propagation.

The implementation must prioritize:
- Compact clause representation.
- Cache locality.
- Efficient literal traversal.
- Low allocation overhead.
- Efficient watch-list management.

Propagation performance is a major determinant of total SAT performance.

## 9.5 Variable selection

The initial solver should support configurable strategies.

Candidates include:
- VSIDS.
- LRB.
- Activity-based selection.
- Phase saving.
- Adaptive branching.

The architecture must permit multiple strategies to be tested against actual program-generated formulas.

No single branching heuristic should be permanently assumed optimal.

## 9.6 Clause management

The solver must support:
- Learned clause reduction.
- Clause activity.
- Clause quality metrics.
- Clause minimization.
- Redundancy elimination.
- Selective retention.
- Incremental clause reuse.

Inprocessing techniques must preserve correctness and proof evidence.

## 9.7 SAT result requirements

The solver must return:
- SAT with a satisfying assignment.
- UNSAT with proof evidence.
- UNKNOWN when it cannot establish either result.

Resource exhaustion must never be reported as UNSAT.

---

# 10. Parallel SAT Architecture

## 10.1 Purpose

Parallel solving is part of the initial design.

SCS must not require a complete architectural rewrite to support multiple solver workers.

## 10.2 Portfolio solving

Multiple solver instances execute the same formula with different configurations.

Workers may vary:
- Branching heuristic.
- Restart schedule.
- Initial phase.
- Clause management.
- Variable ordering.
- Search parameters.

The first validated result can terminate redundant work when sufficient evidence is available.

## 10.3 Parallel cube-and-conquer

SCS should investigate dividing difficult formulas into smaller, logically related subproblems.

The decomposition must preserve coverage of the original search space.

Every partition must be accounted for before an overall UNSAT conclusion can be established.

## 10.4 Clause sharing

Parallel workers may exchange learned clauses.

Clause sharing must be selective.

Criteria should include:
- Clause size.
- Clause quality.
- Literal count.
- LBD.
- Expected propagation usefulness.
- Sharing frequency.

Unbounded sharing is prohibited because communication overhead can exceed its benefit.

## 10.5 Parallel execution model

The architecture should support:

- Worker-local assignment state.
- Worker-local search state.
- Worker-local clause databases where appropriate.
- Shared immutable formula data.
- Controlled learned-clause exchange.
- Coordinated cancellation.
- Proof evidence collection.

The design must minimize lock contention and unnecessary shared mutable state.

## 10.6 Distinction between solver parallelism and program concurrency

Parallel SAT workers are separate from reasoning about concurrent C++ programs.

The initial parallel architecture concerns solving the formula.

Target-program concurrency requires its own semantic model.

---

# 11. Incremental Solving

## 11.1 Purpose

SCS must reuse useful work between related queries.

Regenerating and solving an entirely new formula for every property would waste substantial computational effort.

## 11.2 Formula management

The formula manager should maintain:

1. Base program constraints.
2. Function-level constraints.
3. Memory constraints.
4. Execution constraints.
5. Property-specific constraints.
6. Query assumptions.
7. Learned information.

## 11.3 Activation variables

Property-specific constraints should support activation literals.

This allows SCS to activate or deactivate queries without necessarily rebuilding the entire formula.

## 11.4 Incremental operations

Required operations include:
- Add constraints.
- Activate constraints.
- Deactivate constraints.
- Solve under assumptions.
- Reuse learned clauses.
- Push and pop query scopes.
- Maintain formula identities.

## 11.5 Incremental invalidation

When source code changes, SCS should identify which semantic representations and constraints are affected.

Unaffected components may be reused when semantic dependencies permit it.

Reuse must never silently preserve constraints that depend on modified code.

---

# 12. Bug Discovery

## 12.1 Purpose

The bug discovery subsystem formulates program correctness and safety violations as SAT queries.

It does not independently inspect source code to produce conclusions.

## 12.2 Finding types

Initial targets include:

### Arithmetic
- Overflow.
- Underflow.
- Division by zero.
- Invalid shifts.
- Incorrect conversions.
- Arithmetic boundary violations.

### Memory
- Out-of-bounds access.
- Use-after-free.
- Invalid pointer access.
- Double-free.
- Invalid object lifetime.
- Invalid memory operations.

### Control flow
- Unreachable code conditions.
- Contradictory conditions.
- Incorrect state transitions.
- Assertion violations.
- Contract violations.

### Runtime behavior
- Invalid execution conditions.
- Unhandled exceptional conditions.
- Specified resource-bound violations.

## 12.3 Correctness properties

SCS must distinguish language-level violations from application-specific correctness violations.

Language-level issues can often be formulated directly from C++ semantics.

Application-specific bugs require a correctness condition, such as:
- An assertion.
- A contract.
- An expected result.
- A state invariant.
- A reference implementation.
- A documented application requirement.

SCS cannot mathematically infer every developer's intended behavior from source code alone.

## 12.4 Query formulation

For a program formula F and violation condition V:

SAT(F AND V)

A satisfying assignment represents an execution that violates the selected property.

## 12.5 Multi-finding discovery

SCS should support discovering multiple distinct bug classes.

After a finding, it may add a blocking clause to exclude the already discovered bug signature.

Blocking must operate on an appropriate projected finding identity rather than necessarily excluding only one exact input assignment.

This prevents reporting thousands of input combinations as thousands of distinct bugs.

## 12.6 Bug result

Every finding should contain:

- Bug classification.
- Relevant source location.
- Triggering inputs.
- Required execution conditions.
- Intermediate values.
- Relevant memory state.
- Violated property.
- Reproduction information.
- Reasoning scope.
- Supporting evidence.

---

# 13. Equivalence-Based Optimization

## 13.1 Purpose

SCS discovers less expensive implementations while preserving program semantics.

Equivalence checking is mandatory for accepting an optimization.

## 13.2 Fundamental equivalence query

Given an original program P and candidate Q:

Construct a difference formula:

M(x) = [P(x) != Q(x)]

Then solve:

SAT(M)

Results:

- SAT: a counterexample exists, so equivalence has not been established.
- UNSAT: the programs are equivalent under the encoded semantic assumptions and scope.
- UNKNOWN: equivalence remains unestablished.

## 13.3 Candidate generation

SCS should begin with a library of known transformations and structurally generated alternatives.

Examples:
- Arithmetic identities.
- Redundant operation elimination.
- Equivalent Boolean expressions.
- Control-flow simplification.
- Memory-operation simplification.
- Equivalent instruction sequences.

Candidate generation must operate on existing code regions and concrete transformation alternatives.

SCS is not an unrestricted hole-filling or arbitrary program synthesis engine.

## 13.4 SAT-guided optimization

SAT should also help select compatible transformations.

Each candidate transformation may have:
- Applicability constraints.
- Compatibility constraints.
- Dependency constraints.
- Semantic assumptions.
- Estimated cost.

SCS may encode transformation-selection and cost-bound problems using Boolean and cardinality or pseudo-Boolean constraints.

The selected candidate must subsequently pass equivalence checking.

## 13.5 Cost model

The optimization system should support several objectives.

### Execution cost
- Estimated instruction cost.
- Measured latency.
- Operation counts.
- Memory access costs.

### Resource cost
- Code size.
- Register pressure.
- Stack usage.
- Memory consumption.
- Allocation overhead.

### Execution characteristics
- Dependency depth.
- Parallelism potential.
- Cache behavior estimates.
- Branch behavior estimates.

## 13.6 Cost evaluation

Estimated costs are useful for searching.

Actual performance must be evaluated through controlled measurements when performance improvement is claimed.

The system must not assume:
- Fewer instructions always means faster execution.
- Fewer operations always means lower latency.
- Smaller code always means better cache behavior.
- A mathematically simpler expression always compiles to better machine code.

## 13.7 Optimization output

Each accepted optimization should include:
- Original code region.
- Candidate code region.
- Transformation description.
- Equivalence result.
- Counterexample status.
- Cost estimates.
- Benchmark results, where available.
- Supporting proof evidence.

SCS should produce concrete transformation proposals or patches, not silently modify the user's program.

---

# 14. Security Discovery

## 14.1 Purpose

Security discovery formulates violations of security properties as SAT problems.

## 14.2 Security properties

Initial properties include:

- Authorization.
- Access control.
- Memory isolation.
- Privilege boundaries.
- Confidentiality.
- Integrity.
- Information flow.
- Trust-boundary enforcement.

## 14.3 Authorization queries

A security query may ask:

Can an execution reach a protected operation without satisfying its authorization condition?

This becomes a satisfiability problem involving:
- Execution conditions.
- Input constraints.
- Permission state.
- Access-control conditions.
- Protected operation reachability.

## 14.4 Information-flow queries

SCS should support relational encoding of two program executions.

The two executions share public inputs but may have different secret inputs.

A confidentiality violation exists when the public observations differ under the conditions where they should remain equivalent.

Conceptually:

P(public, secret1) = output1

P(public, secret2) = output2

The security property requires the relevant public observations to remain equal.

A SAT assignment demonstrating a difference represents a possible information leak under the encoded model.

## 14.5 Trust annotations

SCS should support explicit security metadata.

Examples:
- Secret.
- Public.
- Trusted.
- Untrusted.
- Privileged.
- Protected.
- Authorized.

Security policies must be traceable to user configuration, source annotations, or documented assumptions.

SCS must not pretend to discover an application's security policy without being given sufficient information to define it.

## 14.6 Security output

Findings must include:
- Violated security property.
- Source locations.
- Triggering inputs.
- Relevant execution conditions.
- Sensitive and observable values where applicable.
- Access-control state.
- Reproduction information.
- Evidence.

---

# 15. C++ Concurrency and Memory Model

## 15.1 Purpose

Eventually, SCS must reason about concurrent C++ programs.

This is separate from parallelism within the SAT engine.

## 15.2 Concurrency representation

The semantic model should represent:
- Threads.
- Thread-local state.
- Shared memory.
- Atomic operations.
- Memory ordering.
- Synchronization.
- Relevant execution interleavings.

## 15.3 Bounded concurrency

Initial concurrency support should use finite execution bounds and bounded scheduling constraints.

The solver should be capable of determining whether a specified concurrent violation can occur within the encoded schedule scope.

## 15.4 Findings

Potential findings include:
- Data races.
- Invalid synchronization assumptions.
- Incorrect atomic protocols.
- Unexpected interleavings.
- Concurrent invariant violations.
- Invalid resource-state transitions.

Unsupported C++ concurrency semantics must be explicitly reported.

---

# 16. Counterexample Reconstruction

## 16.1 Purpose

SAT assignments must be converted into understandable program-level results.

A raw Boolean assignment is insufficient as a developer-facing result.

## 16.2 Reconstruction

The result subsystem must reconstruct:
- Original input values.
- Relevant branch decisions.
- Intermediate program values.
- Memory state.
- Function calls.
- Execution transitions.
- Violated property.

## 16.3 Source mapping

Every reconstructed operation should map back to its source representation.

The result must identify the original source statements responsible for the relevant behavior.

## 16.4 Witness validation

Where applicable, SCS should replay satisfying inputs against the original program under the same environment and configuration.

Replay is supplementary evidence.

It must not replace the SAT result or be used to invalidate a logically valid witness merely because the reproduction environment differs.

## 16.5 Finding explanations

The system should explain:

1. What property was violated.
2. Which input conditions caused the violation.
3. Which execution conditions were necessary.
4. Which source operations were involved.
5. Why the result satisfies the encoded formula.
6. What limitations apply to the result.

---

# 17. Proof Certificates and Independent Verification

## 17.1 Purpose

SCS must support independent verification of SAT results.

The system should not require users to trust every internal operation of the full SAT solver.

## 17.2 SAT evidence

For SAT:
- Store the satisfying assignment.
- Store formula identity.
- Store assumptions.
- Store semantic configuration.
- Store execution bounds.
- Preserve witness reconstruction information.

The assignment must be independently checkable against the generated formula.

## 17.3 UNSAT evidence

For UNSAT:
- Generate a proof log.
- Preserve the original formula identity.
- Preserve query assumptions.
- Record solver configuration.
- Support independent certificate checking.

The system should investigate established proof formats such as DRAT and LRAT.

A small independent proof checker should form a separate trust boundary.

## 17.4 Proof-chain integrity

SCS must distinguish:

1. Correct source interpretation.
2. Correct semantic translation.
3. Correct constraint encoding.
4. Correct SAT solving.
5. Correct result reconstruction.
6. Correct certificate checking.

A valid UNSAT certificate proves that a particular formula is unsatisfiable.

It does not independently prove that the formula correctly represents the original program.

## 17.5 Evidence provenance

Every significant result should retain:
- Source hash.
- Configuration hash.
- Semantic representation identity.
- Constraint formula identity.
- Solver version.
- Solver configuration.
- Proof or assignment.
- Execution scope.
- Result classification.

---

# 18. Incremental Discovery Across a Codebase

## 18.1 Purpose

SCS should eventually support reasoning over large projects rather than only isolated functions.

## 18.2 Project representation

The system should represent relationships between:
- Translation units.
- Functions.
- Call sites.
- Global state.
- Shared memory.
- Data dependencies.
- Execution dependencies.

These relationships support constraint construction and query scoping.

They are not independent static-analysis findings.

## 18.3 Query scoping

A query may target:
- An expression.
- A function.
- A group of functions.
- A module.
- A translation unit.
- An entire program.

The selected scope must preserve every relevant dependency.

## 18.4 Reuse

Previously generated semantic representations and constraints may be reused when their dependencies remain unchanged.

Changes to source code must trigger appropriate invalidation.

## 18.5 Large-program strategy

SCS should investigate:
- Function-level encoding.
- Interprocedural constraint composition.
- Shared memory-state representations.
- Incremental dependency updates.
- Query-specific activation.
- Parallel independent queries.

The system must not omit relevant program behavior simply to reduce formula size.

---

# 19. Performance Engineering

## 19.1 Primary objectives

SCS should optimize:

1. Total solving time.
2. Propagation throughput.
3. Memory consumption.
4. Formula-generation time.
5. Incremental query overhead.
6. Parallel scaling.
7. Counterexample reconstruction time.

## 19.2 Solver benchmarks

The SAT engine should be evaluated against:
- Standard SAT benchmarks.
- Application-generated formulas.
- Bit-vector-heavy formulas.
- Arithmetic-heavy formulas.
- Memory-heavy formulas.
- Long execution formulas.
- Incremental workloads.
- Parallel workloads.

## 19.3 Encoding benchmarks

Measure:
- Variables generated.
- Clauses generated.
- Encoding time.
- Formula memory footprint.
- Gate counts.
- Propagation behavior.
- Solving time.

## 19.4 Parallel benchmarks

Measure:
- Single-worker baseline.
- Worker scaling.
- Speedup.
- Communication overhead.
- Learned clause usefulness.
- Memory overhead.
- Load balancing.

## 19.5 Performance reporting

All performance claims must specify:
- Hardware.
- Compiler.
- Build configuration.
- Dataset.
- Workload.
- Warmup policy.
- Repetition count.
- Statistical measurement.
- Correctness validation.

---

# 20. Reliability and Error Handling

SCS must fail explicitly when it cannot establish a reliable result.

Important failure categories include:

- Unsupported language construct.
- Unsupported semantic operation.
- Incomplete environment model.
- Encoding failure.
- Solver interruption.
- Memory exhaustion.
- Time-budget exhaustion.
- Proof-generation failure.
- Certificate-checking failure.
- Incomplete execution scope.

The system must not turn any of these into a false claim of correctness.

Results must expose the exact reason for incompleteness.

---

# 21. Codebase Architecture

The initial source tree should be organized as follows.

```text
SCS/
|
+-- CMakeLists.txt
+-- README.md
+-- docs/
|
+-- source/
|   |
|   +-- frontend/
|   |   +-- clang/
|   |   +-- parser/
|   |   +-- source_manager/
|   |   +-- language_config/
|   |
|   +-- program/
|   |   +-- ast_bridge/
|   |   +-- semantic_ir/
|   |   +-- provenance/
|   |   +-- control_flow/
|   |
|   +-- semantics/
|   |   +-- boolean/
|   |   +-- bitvector/
|   |   +-- arithmetic/
|   |   +-- floating_point/
|   |   +-- memory/
|   |   +-- objects/
|   |   +-- concurrency/
|   |   +-- execution/
|   |
|   +-- constraints/
|   |   +-- expression_ir/
|   |   +-- circuits/
|   |   +-- bitblasting/
|   |   +-- cnf/
|   |   +-- provenance/
|   |
|   +-- solver/
|   |   +-- formula/
|   |   +-- variables/
|   |   +-- clauses/
|   |   +-- propagation/
|   |   +-- cdcl/
|   |   +-- conflict_analysis/
|   |   +-- branching/
|   |   +-- restart/
|   |   +-- inprocessing/
|   |   +-- incremental/
|   |   +-- proof/
|   |
|   +-- parallel/
|   |   +-- workers/
|   |   +-- portfolio/
|   |   +-- clause_sharing/
|   |   +-- partitioning/
|   |   +-- coordination/
|   |
|   +-- reasoning/
|   |   +-- bounded/
|   |   +-- induction/
|   |   +-- properties/
|   |   +-- contracts/
|   |
|   +-- discovery/
|   |   +-- bugs/
|   |   +-- optimization/
|   |   +-- security/
|   |
|   +-- results/
|   |   +-- counterexamples/
|   |   +-- reconstruction/
|   |   +-- explanations/
|   |   +-- certificates/
|   |
|   +-- verification/
|   |   +-- proof_checker/
|   |   +-- encoding_tests/
|   |   +-- witness_validation/
|   |
|   +-- runtime/
|   |   +-- configuration/
|   |   +-- resource_limits/
|   |   +-- logging/
|   |
|   +-- benchmarks/
|
+-- tests/
|   +-- unit/
|   +-- integration/
|   +-- semantic/
|   +-- solver/
|   +-- encoding/
|   +-- parallel/
|   +-- regression/
|   +-- stress/
|
+-- tools/
    +-- scs_cli/
    +-- formula_inspector/
    +-- proof_inspector/
    +-- benchmark_runner/
```

Subsystem boundaries must remain clear.

The frontend must not directly manipulate solver internals.

Discovery domains must not directly construct arbitrary solver state.

All reasoning must pass through the semantic and constraint interfaces.

---

# 22. Implementation Roadmap

Development should proceed in dependency order.

## Phase 1: Project foundation

- Establish C++23 build infrastructure.
- Establish Clang frontend integration.
- Establish testing infrastructure.
- Define core interfaces.
- Define source provenance.

**Completion:** SCS can ingest and represent a supported C++23 program.

## Phase 2: Semantic foundation

- Boolean values.
- Integer types.
- Arithmetic.
- Comparisons.
- Conditional operations.
- Initial control-flow representation.
- Basic execution representation.

**Completion:** SCS can accurately represent a defined initial subset of C++23 operations.

## Phase 3: Constraint infrastructure

- Constraint IR.
- Boolean expression encoding.
- Bit-vector expression encoding.
- Arithmetic circuits.
- CNF generation.
- Formula provenance.

**Completion:** Program expressions can be translated into SAT formulas.

## Phase 4: Native SAT engine

- Clause storage.
- Literal representation.
- Unit propagation.
- CDCL.
- First-UIP.
- Backtracking.
- Branching.
- Restarts.
- Proof logging.

**Completion:** The native solver passes correctness and performance benchmarks.

## Phase 5: Incremental and parallel solving

- Assumptions.
- Activation literals.
- Incremental formulas.
- Portfolio workers.
- Clause sharing.
- Worker coordination.
- Parallel correctness testing.

**Completion:** SCS can solve related queries incrementally and run multiple solver workers.

## Phase 6: Bounded program reasoning

- Branch conditions.
- Execution transitions.
- Bounded loops.
- Function calls.
- Initial memory modeling.
- Counterexample reconstruction.

**Completion:** SCS can find reproducible violations within declared execution bounds.

## Phase 7: Bug discovery

- Arithmetic violations.
- Memory safety violations.
- Assertions.
- Contracts.
- Multi-finding discovery.
- Finding deduplication.

**Completion:** SCS can discover and report multiple distinct bug classes.

## Phase 8: Induction

- Base-case construction.
- Inductive-step construction.
- k-induction.
- Invariant validation.
- Proof evidence.

**Completion:** SCS can prove supported properties beyond finite execution bounds when the induction obligations succeed.

## Phase 9: Optimization

- Transformation library.
- Candidate enumeration.
- Equivalence miters.
- Candidate compatibility.
- Cost constraints.
- Performance benchmarking.
- Optimization reports.

**Completion:** SCS can find, verify, and rank equivalent alternatives to existing code.

## Phase 10: Security

- Security annotations.
- Authorization constraints.
- Information-flow properties.
- Relational execution encoding.
- Security counterexamples.

**Completion:** SCS can discover supported security-property violations.

## Phase 11: Extended language and memory coverage

- More C++23 constructs.
- Floating-point operations.
- Standard library models.
- Dynamic dispatch.
- Advanced object lifetime semantics.
- Concurrent execution.
- Atomic memory ordering.

**Completion:** Substantially expanded C++23 semantic coverage.

## Phase 12: Whole-program scalability

- Interprocedural reasoning.
- Cross-translation-unit modeling.
- Incremental project updates.
- Large formula management.
- Distributed solving research.
- Large-scale benchmarks.

**Completion:** SCS can reason efficiently about substantially larger software systems.

---

# 23. Testing Requirements

Every subsystem must have independent correctness tests.

## 23.1 SAT engine tests

Include:
- SAT instances.
- UNSAT instances.
- Difficult conflict structures.
- Long propagation sequences.
- Restart behavior.
- Incremental queries.
- Proof validation.
- Parallel worker agreement.

## 23.2 Encoding tests

Every semantic operator must have tests against its specified mathematical behavior.

Include:
- Signed arithmetic.
- Unsigned arithmetic.
- Width conversions.
- Overflow conditions.
- Comparisons.
- Shifts.
- Multiplication.
- Division.
- Memory reads and writes.

## 23.3 Frontend tests

Include:
- Parsing.
- Overloads.
- Templates.
- Type conversions.
- Control flow.
- Object lifetimes.
- Exceptions.
- Undefined behavior conditions.

## 23.4 End-to-end tests

A complete test should include:

1. A C++23 source program.
2. A known property.
3. Semantic translation.
4. Formula generation.
5. SAT solving.
6. Result reconstruction.
7. Independent evidence validation.

## 23.5 Regression requirements

Every confirmed semantic or solver bug must produce a regression test.

A correction is not complete until the corresponding test passes.

---

# 24. Result and Completeness Classification

SCS must use explicit result categories.

| Result | Meaning |
|---|---|
| SAT | A satisfying assignment was found |
| UNSAT | The encoded formula was proven unsatisfiable |
| UNKNOWN | Neither result was established |
| INCOMPLETE | The requested reasoning scope was not fully covered |
| UNSUPPORTED | Required semantics cannot currently be represented |

Results should additionally identify their reasoning scope.

Examples:

- SAT, bounded to 100 execution transitions.
- UNSAT, bounded to 100 execution transitions.
- UNSAT, base and inductive step proven for property P.
- SAT, under target configuration X.
- UNKNOWN, solver budget exhausted.
- INCOMPLETE, unsupported external function model.

An UNSAT result must never be presented as proof that an unrestricted program is bug-free unless an appropriate unrestricted proof has actually been established.

---

# 25. Explicit Non-Goals

SCS must not gradually turn into a collection of unrelated program-analysis tools.

The following are outside its central identity:

### General compiler development

SCS may produce transformation proposals and patches, but compilation and code generation are not its primary function.

### Static-analysis framework

SCS does not primarily inspect source code using independent rule-based analysis passes.

Its discoveries must be based on encoded program constraints and SAT reasoning.

### Hole-filling and arbitrary code synthesis

SCS does not primarily construct programs by filling arbitrary missing code regions.

Optimization candidate generation is limited to concrete transformation alternatives that are subsequently verified.

### General-purpose symbolic execution

SCS does not rely on a separate path-by-path symbolic execution engine.

Program paths and conditions are represented in logical formulas.

### General-purpose theorem proving

The system uses SAT-based induction and constraint reasoning for its supported properties. It is not intended to become an unrestricted mathematical theorem prover.

---

# 26. Acceptance Criteria

The foundational architecture is considered established when the following conditions are satisfied.

1. C++23 source code can be ingested through the frontend.
2. Supported expressions have a precise semantic representation.
3. Program operations can be encoded into CNF.
4. The native CDCL solver can solve SAT and UNSAT instances correctly.
5. UNSAT results can produce independently checkable proof evidence.
6. Incremental queries can reuse previous solver information safely.
7. Multiple parallel solver workers can cooperate without compromising correctness.
8. Bounded execution can be represented as SAT constraints.
9. SAT assignments can be reconstructed as program-level counterexamples.
10. Equivalence checking can establish equivalence for supported program fragments.
11. Security properties can be expressed as SAT queries.
12. Incomplete and unsupported cases are explicitly reported.

---

# 27. Long-Term Technical Goals

The long-term objective is a SAT-based system capable of reasoning about substantial portions of real C++23 software.

Research priorities include:

- More compact program encodings.
- More efficient bit-vector circuits.
- Better memory representations.
- Adaptive branching heuristics.
- Better learned-clause management.
- Parallel search improvements.
- Incremental whole-program solving.
- More efficient induction obligations.
- Faster equivalence checking.
- More scalable relational security queries.
- Improved counterexample reconstruction.

Performance must be measured against realistic software workloads, not optimized exclusively for synthetic SAT benchmarks.

# 28. Final Architectural Rule

SCS has one central reasoning engine.

It must not have three unrelated engines for bugs, optimization, and security.

The same program representation must be usable to formulate all three categories of questions.

The same constraint infrastructure must translate those questions.

The same native SAT solver must solve them.

The same evidence infrastructure must validate their results.

**The defining operation of SCS is to run SAT reasoning over the semantics of existing programs.**

Everything else exists to make that operation accurate, scalable, parallel, and useful.
