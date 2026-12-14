## Low-Latency and Zero-GC Engineering

Low-latency and zero-GC Java development are fundamental learning objectives of this project, alongside software architecture and financial markets knowledge.

The system should serve as a practical environment for understanding how high-performance electronic trading systems are designed and implemented.

Consider performance implications throughout development, particularly when making decisions about architecture, data structures, memory management, object lifecycles and communication between components.

### Areas of Emphasis

- Allocation-free processing in latency-sensitive paths.
- Object preallocation, reuse and pooling.
- Primitive types and primitive collections.
- Data-oriented design and memory layout.
- Cache locality and CPU cache behavior.
- Mutable state ownership and object lifecycles.
- Single-writer architectures.
- Lock-free and wait-free data structures, where appropriate.
- Ring buffers and sequencer-based architectures.
- Java Memory Model and memory visibility.
- False sharing and cache contention.
- Binary message encoding and serialization.
- On-heap versus off-heap memory.
- JVM internals, JIT compilation and garbage collection.
- Mechanical sympathy.
- Deterministic event processing.
- Latency distributions and tail latency.

### Performance Design Principles

Distinguish between initialization, control-plane operations and latency-sensitive processing paths.

Allocations during initialization or noncritical operations are acceptable. Where practical, aim for allocation-free steady-state processing within latency-sensitive components.

Consider the performance characteristics of architectural decisions before implementation, rather than treating performance exclusively as a final optimization step.

However, do not sacrifice correctness or introduce unnecessary complexity solely to eliminate allocations.

When appropriate, compare conventional Java implementations against low-latency alternatives to understand their relative advantages and disadvantages.

### Measurement and Validation

Use appropriate profiling and benchmarking tools to investigate:

- Bytes allocated per operation.
- Garbage collection frequency and pauses.
- Throughput.
- Median latency.
- p95, p99 and p99.9 latency.
- Memory footprint.
- CPU utilization.
- Performance under varying workloads.

Do not assume an implementation is faster or allocation-free without measurement. Account for JVM warmup, JIT compilation, dead code elimination and benchmarking methodology.

### Educational Approach

Explain the underlying mechanisms behind performance improvements rather than simply applying optimization techniques.

When introducing a low-latency technique, discuss:

- What problem it addresses.
- How the underlying JVM or hardware behaves.
- Why conventional implementations may perform differently.
- What trade-offs the technique introduces.
- Whether the improvement is supported by measurements.
- How the technique relates to electronic trading systems.

The objective is to develop the engineering judgment necessary to independently design, implement, evaluate and maintain low-latency Java systems.

Zero-GC development should be a recurring consideration throughout the project, not an isolated development milestone.