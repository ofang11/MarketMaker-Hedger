# Fixed Income Trading Lab

## 1. Project Overview

Build a simplified, high-performance fixed income electronic trading simulator in Java from the perspective of a dealer.

The eventual system may simulate receiving client trades, pricing Treasury securities, managing inventory, calculating interest rate risk, executing orders, and automatically hedging exposure using Treasury futures.

The project is primarily an educational exercise intended to develop the knowledge and engineering judgment required to independently design, implement, understand, and evaluate electronic trading systems.

The project is centered around three equally important pillars:

1. Software architecture and design.
2. Low-latency and zero-GC engineering.
3. Financial markets and electronic trading.

The project should evolve organically as my understanding improves. Learning depth and transferable knowledge take priority over feature completion.

There is no fixed development schedule or mandatory completion date.

## 2. Learning Objectives

### Software Architecture and Design

Develop a deeper understanding of:

- Object-oriented programming and design principles.
- Data-oriented programming.
- Domain modeling.
- Component responsibilities and architectural boundaries.
- Separation of concerns.
- Coupling and cohesion.
- Composition versus inheritance.
- Dependency inversion and dependency injection.
- Design patterns and their practical applications.
- Interface design and abstraction.
- Event-driven architectures.
- State management and ownership.
- State machines.
- Concurrency and multithreaded system design.
- Deterministic processing.
- Extensibility, maintainability and testability.
- Architectural trade-offs.

The objective is not simply to become familiar with design patterns, but to develop the judgment necessary to determine when and why particular designs are appropriate.

### Low-Latency and Zero-GC Engineering

Develop a deeper understanding of:

- High-performance Java development.
- Allocation-free processing.
- Java memory management.
- JVM internals.
- Garbage collection mechanisms.
- JIT compilation and JVM optimizations.
- Object preallocation, reuse and pooling.
- Primitive types and primitive collections.
- Data structures optimized for latency.
- Data-oriented design and memory layout.
- CPU architecture and cache behavior.
- Cache locality.
- Pointer indirection.
- False sharing and cache contention.
- Mechanical sympathy.
- The Java Memory Model.
- Memory visibility and memory barriers.
- Atomic operations.
- Lock-free and wait-free algorithms.
- Single-writer architectures.
- Ring buffers.
- Sequencer-based architectures.
- Inter-thread communication.
- Busy spinning and alternative waiting strategies.
- Binary message encoding and serialization.
- On-heap and off-heap memory.
- Performance profiling and benchmarking.
- Throughput and tail latency.

The objective is to understand how low-latency systems work beneath their abstractions, rather than simply learning how to operate within an existing high-performance framework.

### Financial Markets and Electronic Trading

Develop a deeper understanding of:

- Fixed income instruments.
- US Treasury securities.
- Treasury futures.
- Bond pricing and valuation.
- Yield and interest rates.
- Yield curves.
- Duration, convexity and DV01.
- Interest rate risk.
- Portfolio risk.
- Market microstructure.
- Dealer market making.
- Liquidity and bid-ask spreads.
- Inventory management.
- Order management.
- Electronic execution.
- Execution algorithms.
- Automated hedging.
- Basis risk.
- Trade processing.
- P&L calculation and attribution.
- Transaction costs and market impact.

The objective is to understand the financial reasoning behind trading systems and algorithms, rather than treating financial requirements as black-box specifications.

## 3. Development Philosophy

This project is not driven by a fixed specification or deadline.

Requirements, architecture, implementation details and financial models should evolve as new concepts are introduced and better approaches are identified.

Development should be incremental and exploratory.

Favor:

- Understanding problems before implementing solutions.
- Evaluating multiple architectural approaches.
- Clearly defining component responsibilities.
- Understanding the underlying mechanisms behind abstractions.
- Experimenting with alternative implementations.
- Establishing correctness through testing.
- Measuring performance rather than assuming it.
- Revisiting earlier implementations when there is educational value.
- Documenting significant decisions and their rationale.

Avoid:

- Implementing features solely because they appear in this document.
- Introducing complexity for hypothetical future requirements.
- Forcing design patterns into implementations.
- Blindly following industry conventions without understanding them.
- Introducing dependencies that unnecessarily obscure important concepts.
- Prioritizing feature completion over conceptual understanding.
- Assuming sophisticated architecture is inherently better architecture.
- Optimizing without understanding the underlying performance problem.

There is no requirement to implement every feature described in this document.

## 4. Low-Latency and Zero-GC Design Principles

Low-latency and zero-GC development should be recurring architectural considerations throughout the project, not isolated optimization milestones.

Consider performance implications from the beginning when making decisions about:

- Data structures.
- Object lifecycles.
- Memory ownership.
- State mutation.
- Component boundaries.
- Communication between components.
- Message representation.
- Data storage and access patterns.
- Threading models.
- Algorithm selection.

### Allocation Management

Distinguish between:

- Application initialization.
- Configuration and control-plane operations.
- Non-latency-sensitive processing.
- Latency-sensitive steady-state processing.

Allocations during initialization and noncritical operations are acceptable.

Where practical, aim for allocation-free steady-state processing in latency-sensitive components.

Investigate sources of allocation, including:

- Object creation.
- Autoboxing.
- Temporary objects.
- String operations.
- Collection resizing.
- Iterators.
- Capturing lambdas.
- Serialization.
- Exception construction.
- Logging.

Understand how JVM optimizations, including escape analysis, may affect actual allocation behavior.

Do not assume that source code containing an allocation necessarily produces a heap allocation at runtime, or that an implementation is allocation-free simply because it contains no explicit object creation.

### Memory and Data-Oriented Design

Explore how data representation affects performance.

Potential areas of experimentation include:

- Arrays of objects versus structures of arrays.
- Primitive collections versus standard Java collections.
- Contiguous versus scattered memory access.
- Mutable versus immutable objects.
- Object pooling versus indexed, preallocated storage.
- Fixed-point arithmetic versus floating-point arithmetic.
- Object references versus integer identifiers.
- Heap versus off-heap storage.
- Precomputed values versus repeated calculations.

Understand how these choices affect:

- Allocation rates.
- Memory footprint.
- CPU cache utilization.
- Pointer chasing.
- Garbage collection.
- Numerical correctness.
- Code complexity.
- Maintainability.

### Concurrency and State Ownership

Explore different approaches to managing concurrent systems, including:

- Single-threaded event loops.
- Single-writer architectures.
- Multiple-reader architectures.
- Producer-consumer models.
- Ring buffers.
- Shared mutable state.
- Message passing.
- Locks and synchronization.
- Atomic operations.
- Memory barriers.
- Lock-free communication.
- Backpressure.

Understand the correctness guarantees and performance trade-offs associated with each approach.

Do not introduce multithreading solely because the eventual system is intended to be high-performance. Consider whether concurrency provides a measurable benefit and whether it introduces unnecessary complexity.

### Performance Measurement

Use profiling and benchmarking to investigate:

- Bytes allocated per operation.
- Allocation rates.
- Garbage collection activity.
- Throughput.
- Median latency.
- p95, p99 and p99.9 latency.
- Memory footprint.
- CPU utilization.
- Cache behavior, where measurable.
- Performance under different workloads.

Understand common benchmarking pitfalls, including:

- Insufficient JVM warmup.
- JIT compilation effects.
- Dead code elimination.
- Constant folding.
- Unrealistic workloads.
- Coordinated omission.
- Environmental noise.
- Operating system scheduling.
- Benchmark measurement overhead.

Do not claim an implementation is faster, lower-latency or allocation-free without appropriate evidence.

### Balancing Performance and Correctness

Performance should influence architectural decisions from the beginning, but correctness must not be sacrificed for optimization.

When appropriate, implement and compare both conventional Java solutions and low-latency alternatives.

For example:

| Conventional approach | Potential low-latency alternative |
| --- | --- |
| HashMap with boxed keys | Primitive-key hash map |
| Per-event object creation | Preallocated or reusable messages |
| Array of objects | Struct of arrays |
| LinkedList | Indexed or intrusive linked structures |
| BlockingQueue | Preallocated ring buffer |
| String identifiers | Integer identifiers |
| Shared mutable state | Single-writer architecture |
| JSON messages | Fixed-layout binary encoding |
| Dynamic collection growth | Fixed-capacity storage |
| Repeated financial calculations | Precomputation or caching |

These alternatives are examples for investigation, not mandatory implementation requirements.

The objective is to understand why and under what circumstances particular techniques are beneficial.

## 5. Potential Technology Stack

The following technologies may be appropriate:

### Core Development

- Java 21 or a suitable newer LTS version.
- Gradle.
- JUnit 5.
- Git.

### Performance Engineering

- JMH for microbenchmarking.
- Java Flight Recorder for runtime and allocation profiling.
- async-profiler for CPU and allocation profiling.
- Java Mission Control for profiling analysis.

### Potential Libraries and Frameworks

- Agrona for primitive collections and low-level utilities.
- Aeron for low-latency messaging.
- LMAX Disruptor for ring-buffer-based inter-thread communication.
- Simple Binary Encoding (SBE) for binary messages.
- Chronicle Queue for persistent event journaling.
- OpenGamma Strata as a financial analytics reference.

### Visualization and Research

- Python for financial research, independent calculation validation and data analysis.
- A lightweight dashboard or visualization interface if useful.

Technology choices are open to discussion.

Prefer standard Java and minimal dependencies initially.

Where educationally valuable, implement simplified versions of foundational mechanisms before adopting libraries that provide them.

Libraries should be introduced when their benefits and underlying mechanisms are understood.

Avoid introducing enterprise frameworks, distributed infrastructure or external services without a demonstrated need.

A single JVM and single-threaded event loop may be appropriate starting points.

## 6. Potential System Components

The eventual system may include the following responsibilities.

### Instrument Reference Data

Represent financial instruments and their static characteristics.

Potential responsibilities:

- Treasury note definitions.
- Treasury futures contract definitions.
- Instrument identifiers.
- Coupon rates.
- Maturity dates.
- Contract specifications.
- Tick sizes.
- Instrument lookup and storage.

### Market Data

Represent and distribute market-dependent information.

Potential responsibilities:

- Bond prices.
- Yields.
- Futures prices.
- Bid and ask prices.
- Market depth.
- Market data updates.
- Market snapshots.
- Synthetic market data generation.

### Pricing and Analytics

Calculate instrument values and financial sensitivities.

Potential responsibilities:

- Bond pricing.
- Cash flow generation.
- Yield calculations.
- Accrued interest.
- Duration.
- Convexity.
- DV01.
- Discount factors.
- Scenario valuation.

### Event Sequencer

Provide ordered and potentially deterministic event processing.

Potential responsibilities:

- Event sequencing.
- Event publication and consumption.
- Message ordering.
- State mutation coordination.
- Sequence tracking.
- Inter-component communication.

### Dealer Engine

Simulate the behavior of a fixed income dealer.

Potential responsibilities:

- Client requests.
- Request-for-quote workflows.
- Bid and ask generation.
- Pricing decisions.
- Inventory-sensitive quoting.
- Trade acceptance.
- Quote management.

### Order Management System

Manage the lifecycle of electronic orders.

Potential responsibilities:

- Order creation.
- Order submission.
- Acknowledgments.
- Rejections.
- Partial fills.
- Full fills.
- Cancel requests.
- Order modifications.
- Outstanding quantities.
- Order state transitions.

### Position Manager

Maintain holdings and process trades.

Potential responsibilities:

- Signed instrument positions.
- Trade processing.
- Position updates.
- Average entry prices.
- Inventory management.
- Realized and unrealized P&L.

### Risk Engine

Calculate instrument and portfolio risk.

Potential responsibilities:

- Instrument DV01.
- Position DV01.
- Portfolio DV01.
- Risk aggregation.
- Interest rate sensitivity.
- Scenario analysis.
- Risk limits.
- Yield curve exposure.

### Hedging Engine

Manage and reduce portfolio risk.

Potential responsibilities:

- Hedge sizing.
- Treasury futures selection.
- Hedge thresholds.
- Hedge order generation.
- Outstanding hedge order tracking.
- Partial fill handling.
- Dynamic hedge adjustment.
- Prevention of overhedging.
- Alternative hedging strategies.

### Execution and Exchange Simulation

Simulate order execution and interactions with trading venues.

Potential responsibilities:

- Order matching.
- Simulated fills.
- Partial fills.
- Liquidity constraints.
- Order queues.
- Price-time priority.
- Execution latency.
- Transaction costs.
- Market impact.

### Simulation and Replay

Provide a controlled environment for testing system behavior.

Potential responsibilities:

- Synthetic market scenarios.
- Virtual clocks.
- Seeded randomness.
- Event journaling.
- Deterministic replay.
- State reconstruction.
- Strategy comparison.
- Stress testing.

### Reporting and Monitoring

Provide visibility into system behavior.

Potential responsibilities:

- Inventory tracking.
- Risk exposure.
- P&L.
- Execution quality.
- Hedge effectiveness.
- Latency distributions.
- Throughput.
- Allocation statistics.

These are potential system responsibilities, not predetermined classes, services, packages or architectural boundaries.

Some responsibilities may be combined, separated, redesigned or omitted.

The architecture should emerge from actual requirements and discussions.

## 7. Potential Areas of Development

The following areas provide possible directions for the project. They are not a fixed roadmap or mandatory implementation sequence.

### Fixed Income Instruments and Analytics

Explore Treasury instruments, bond pricing, cash flows, yield to maturity, duration, convexity, DV01 and yield curve fundamentals.

Use this area to investigate domain modeling, numerical precision, dependency management, financial correctness and performance-sensitive calculations.

### Event-Driven Trading Architecture

Explore event processing, sequencing, message representation, state ownership, component communication, simulation clocks and deterministic replay.

Use this area to investigate architectural boundaries, concurrency, memory visibility and allocation-free processing.

### Market Microstructure and Dealer Simulation

Explore market data, client requests, bid-ask spreads, market depth, dealer pricing, inventory-sensitive quoting and simulated exchange behavior.

Use this area to understand how market participants interact and how those interactions can be represented in software.

### Positions, Risk and P&L

Explore trade processing, portfolio holdings, mark-to-market valuation, realized and unrealized P&L, risk aggregation and scenario analysis.

Pay particular attention to financial correctness, accounting invariants, state consistency and units.

### Execution and Automated Hedging

Explore Treasury futures, DV01-based hedging, order lifecycles, execution strategies, hedge thresholds, pending orders, partial fills and transaction costs.

Use this area to investigate state machines, asynchronous workflows, strategy design and interactions between stateful components.

### Low-Latency Infrastructure

Explore ring buffers, binary message encoding, primitive data structures, preallocated message storage, object reuse, single-writer processing and inter-thread communication.

Investigate how infrastructure choices influence both application architecture and runtime performance.

### Simulation and Evaluation

Explore reproducible market scenarios, deterministic replay, strategy evaluation, performance benchmarking and risk visualization.

Compare alternative implementations and strategies using appropriate metrics.

Performance engineering should occur throughout these areas rather than being deferred until the rest of the system is complete.

Prioritize development according to educational value, technical dependencies and evolving interests.

## 8. Initial Financial Assumptions

To reduce initial complexity, consider beginning with the following assumptions:

- Synthetic Treasury instruments and market data.
- Semiannual fixed coupon payments.
- Valuation on a coupon payment date.
- Explicitly provided remaining coupon periods.
- Bond prices quoted per $100 face value.
- Interest rates represented as decimals, such as 0.045 for 4.5%.
- One basis point equal to 0.0001.
- Positive position notional representing long exposure.
- Negative position notional representing short exposure.
- Positive signed DV01 representing exposure that loses value as yields rise.
- Futures DV01 initially represented using configurable approximations.
- Simplified execution and fill behavior.
- Simplified transaction costs and market impact.

These assumptions are intended to reduce initial complexity rather than define permanent limitations.

More realistic financial models may eventually include:

- Settlement date conventions.
- Accrued interest.
- Clean and dirty prices.
- Fractional coupon periods.
- Day count conventions.
- Yield curve construction.
- Discount curve pricing.
- Key rate duration.
- Treasury futures conversion factors.
- Cheapest-to-deliver securities.
- Basis risk.
- Realistic liquidity and execution models.

Clearly distinguish educational simplifications from actual financial market conventions and production implementations.

Document all financial units, conventions and assumptions.

## 9. Initial Development Focus

Begin by exploring Treasury instrument modeling, bond pricing and interest rate risk.

Potential initial functionality includes:

- Representing Treasury note reference data.
- Separating instrument characteristics from dynamic market information.
- Calculating bond prices from coupon rates, yields and remaining cash flows.
- Calculating DV01 using bump-and-reprice.
- Calculating modified duration.
- Representing long and short positions.
- Calculating signed market value and position-level risk.
- Estimating P&L from yield movements.
- Comparing risk approximations against full repricing.

Use this initial work to explore both financial and engineering questions.

### Software Design Questions

- What distinguishes instrument reference data from market data?
- Should financial calculations belong to domain objects or separate components?
- When is immutability appropriate?
- How should dependencies between pricing and risk calculations be structured?
- When should interfaces and abstractions be introduced?
- How should financial quantities and units be represented?
- What responsibilities should each component own?
- How can financial correctness be established through testing?

### Low-Latency Design Questions

- Which calculations may eventually belong to latency-sensitive paths?
- Does the pricing implementation allocate memory?
- What is the cost of repeatedly calling mathematical functions such as Math.pow?
- Can discount factors be calculated incrementally?
- Should cash flow schedules be precomputed?
- What information should be cached?
- How should cached values be invalidated?
- Should instrument identifiers be strings or primitive values?
- How should instrument data be stored for bulk pricing and risk calculations?
- What are the trade-offs between immutable objects and reusable mutable objects?
- How could conventional and optimized implementations be benchmarked fairly?

### Financial Questions

- Why do bond prices and yields move inversely?
- How do coupon rates affect bond pricing?
- What distinguishes notional from market value?
- How does maturity influence interest rate sensitivity?
- What does DV01 measure?
- How does instrument DV01 translate into portfolio risk?
- Why is DV01-based P&L an approximation?
- How do duration and convexity relate to bond pricing?
- Why might DV01 neutrality fail to eliminate all portfolio risk?

These questions are starting points for discussion rather than predetermined design decisions.

The initial implementation does not need to address every question or implement every optimization.

## 10. Testing and Correctness

Testing should be an integral part of development.

Potential testing approaches include:

- Unit testing.
- Integration testing.
- Property-based testing.
- Financial invariant testing.
- State transition testing.
- Deterministic replay verification.
- Concurrency testing.
- Performance regression testing.

Examples of financial invariants:

- Under the simplified coupon-date model, a bond with coupon equal to yield prices at par.
- Increasing yield decreases the price of a conventional fixed-rate bond.
- Doubling position notional doubles position DV01.
- Long and short positions have opposite signed interest rate exposure.
- Zero positions have zero position-level exposure.
- Position changes are consistent with executed quantities.

Examples of system invariants:

- Executed quantity cannot exceed order quantity.
- Invalid order state transitions are rejected.
- Duplicate execution reports do not incorrectly alter positions.
- Sequence numbers remain consistent.
- Replaying the same ordered events produces the same business state under deterministic conditions.
- Outstanding hedge orders are accounted for when calculating additional hedge requirements.
- Reused objects are not accessed after their ownership or validity has expired.

Use independent reference calculations where practical to validate financial implementations.

Distinguish correctness tests from performance benchmarks.

## 11. Architecture Decision Records

Document significant architectural decisions when useful.

A decision record may include:

- The problem being addressed.
- Relevant requirements and constraints.
- Alternatives considered.
- The selected approach.
- Financial and technical implications.
- Expected performance characteristics.
- Trade-offs and limitations.
- Supporting measurements, if available.
- Circumstances under which the decision should be revisited.

Avoid documenting every minor implementation decision.

Focus on decisions that contribute to developing transferable engineering judgment.

## 12. Confidentiality and Project Boundaries

This is an independent, clean-room educational project.

Use only:

- Public financial concepts.
- Publicly available technical information.
- Open-source libraries and documentation.
- Synthetic market data.
- Appropriately licensed public datasets.

Do not reproduce or rely on:

- Proprietary employer source code.
- Internal trading protocols.
- Confidential algorithms or trading strategies.
- Internal system specifications.
- Confidential market or client data.
- Internal performance measurements.
- Employer-specific implementation details.

The application is a research and educational simulator, not a production trading system.

## 13. Current Progress

Day 1 began in Codex after conceptual planning in ChatGPT. The single-module Java 25 build is set up and verified through the Gradle Wrapper. The first Treasury note model is pending discussion.

## 14. Progress Log

Maintain a concise record of:

- Completed functionality.
- Current development focus.
- Significant architectural decisions and their rationale.
- Financial concepts explored.
- Engineering concepts explored.
- Performance experiments and findings.
- Financial and technical assumptions.
- Known limitations.
- Unresolved questions.
- Potential next steps.

Update this document as the project evolves.

Remove or revise outdated proposals when they are no longer relevant.

Documentation should preserve continuity between development sessions without unnecessarily constraining future work.

### Day 1 — Project initialization and Treasury note modeling

- Verified that the shell defaults to Corretto 8. Homebrew OpenJDK 25.0.2 provides a working native ARM64 Java runtime and compiler at `/opt/homebrew/opt/openjdk@25/bin`. Maven is installed. Gradle is absent from `PATH`.
- Agreed on JDK 25 and Gradle. Added a single Java module using Gradle's Java plugin, configured the Java 25 toolchain and pinned the wrapper to Gradle 9.9.4 with a SHA-256 checksum. The README documents how to run the wrapper with the Homebrew JDK.
- Verified the wrapper JAR checksum and ran `./gradlew build javaToolchains` successfully with Homebrew JDK 25.0.2. The Java compilation and test tasks reported `NO-SOURCE`. The JUnit 5 dependency can be added with the first domain tests.
- Proposed an immutable synthetic Treasury note with an instrument identifier and an annual coupon rate expressed as a decimal. An explicit count of remaining semiannual coupon periods belongs to the valuation inputs alongside annual yield. The richer alternative retains the contractual maturity date in reference data and derives cash-flow timing from dates.
- Proposed coupon-date valuation immediately after that day's payment, regular semiannual cash flows, nominal annual yield compounded semiannually, and prices per $100 face value. For a 4% coupon and two remaining payments, the future cash flows are $2 and $102 per $100 face.
- Proposed stateless pricing with explicit inputs. A note definition can be constructed once and reused across yield changes. No performance measurements have been made.
- Next checkpoint: decide whether the first note type includes maturity. Then implement the agreed model and verify its first invariant before moving to pricing and DV01.
