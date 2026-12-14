# Generic libRaft (GlibRaft)

**A C implementation of the Raft consensus algorithm with asynchronous snapshot preparation, enhanced persistence reporting and improved runtime reliability.**

## What is Generic libRaft?

Generic libRaft (GlibRaft) is an open-source, embeddable C library implementing the Raft distributed consensus algorithm.

It is derived from the libraft project originally developed by Canonical and subsequently maintained by the Cowsql project.


Why call it Generic? Well, it is used in a storage system and was made to work with other consensus systems. It's not just a theoretical academic endeavor. It's been tested and changed using a continuation of the prior API that can act as a plug-in library for any generic state machine system.

Generic libRaft extends that Cowsql foundation to better support applications managing large persistent state machines, particularly applications where snapshot generation, metadata recovery and storage operations must coexist with ongoing consensus activity.

Its primary objectives are:

- Maintain a lightweight, embeddable C implementation.
- Reduce event-loop blocking during snapshot preparation.
- Allow application-managed asynchronous snapshot workers.
- Provide explicit snapshot ownership and lifecycle management.
- Improve reporting of persistent storage outcomes.
- Preserve compatibility with existing libraft applications wherever possible.
- Correct identified runtime defects.
- Improve reliability through comprehensive regression and sanitizer testing.
- Remain independent of any particular database, filesystem or storage platform.

## What is Raft?

Raft is a distributed consensus algorithm designed to allow multiple independent computers to agree on a consistent sequence of operations, even when individual computers fail or temporarily lose connectivity.

Originally introduced by Diego Ongaro and John Ousterhout in 2014, Raft divides distributed consensus into several fundamental responsibilities:

- **Leader election:** Selecting a node to coordinate cluster operations.
- **Log replication:** Replicating an ordered sequence of operations across participating nodes.
- **Consensus:** Establishing agreement through a voting majority.
- **State machine replication:** Applying committed operations consistently.
- **Membership management:** Managing changes to cluster membership.
- **Snapshotting:** Consolidating committed state to reduce historical log storage.
- **Failure recovery:** Restoring participating nodes to a consistent state.

Raft allows distributed applications to maintain a consistent authoritative state without requiring every participating node to remain continuously available.

Raft addresses crash failures and network interruptions. It is not a Byzantine fault-tolerant consensus algorithm.

## Who would use Raft?

Raft is particularly useful for applications requiring consistent distributed state, coordinated decision-making and high availability.

Common applications include:

| Application | Example use |
|---|---|
| Distributed filesystems | Namespace and metadata consistency |
| Distributed databases | Transaction ordering and replicated state |
| Software-defined storage | Storage configuration and placement metadata |
| Distributed key-value stores | Consistent replicated records |
| Cluster management | Membership and configuration management |
| Container orchestration | Distributed control-plane state |
| Service discovery | Authoritative service registration |
| Distributed locking | Coordinated ownership and resource allocation |
| Infrastructure management | Consistent configuration and operational state |
| High-availability applications | Replicated application state and failover |

Generic libRaft is particularly suited to developers who want to embed consensus functionality directly into an application without introducing a separate consensus service.

## Where did Generic libRaft come from?

Generic libRaft is a derivative of the original Canonical libraft implementation.

Its development lineage is:

```text
Raft Consensus Algorithm
           |
           v
Canonical libraft
           |
           v
Cowsql libraft
           |
           v
Generic libRaft (GlibRaft)
```

Generic libRaft is based directly on Cowsql libraft version 0.22.1.

The project originated during the development of HiveFS, a distributed filesystem requiring consistent metadata management across multiple storage nodes.

During development, limitations were identified in the available legacy libraft snapshot interface when managing increasingly large metadata state machines.

Snapshot preparation could occupy the Raft event loop for extended periods, delaying unrelated consensus activity, transaction processing and communication between cluster members.

Rather than develop a new consensus implementation or introduce application-specific modifications into the existing library, Generic libRaft was established as an independent project.

The original upstream Git history, authorship, copyright notices and licensing have been preserved.

Generic libRaft does not require HiveFS and is intended to be usable by other applications with similar distributed consensus requirements.

## What has changed compared to Canonical libraft?

Generic libRaft builds upon the functionality inherited from both Canonical libraft and Cowsql libraft.

Its primary additions and improvements concern asynchronous snapshot processing, persistence lifecycle management, runtime reliability and qualification.

### Asynchronous snapshot preparation

Generic libRaft introduces an application-managed asynchronous snapshot preparation interface.

This allows an application to capture a consistent historical state, prepare an immutable snapshot artifact outside the Raft event loop and subsequently return the completed artifact to the library for native persistence.

The objective is to allow consensus operations to continue during potentially expensive application snapshot preparation.

```text
Traditional synchronous preparation

Raft event loop
    |
    +-- Snapshot preparation
    |       |
    |       +-- Application state capture
    |       +-- Serialization
    |       +-- Artifact generation
    |
    +-- Snapshot persistence
    |
    +-- Continue consensus processing
```

```text
Generic libRaft asynchronous preparation

Raft event loop                  Application worker
    |                                    |
    +-- Capture snapshot coordinates --->|
    |                                    +-- Prepare snapshot
    +-- Continue consensus               +-- Serialize state
    +-- Process transactions             +-- Generate artifact
    +-- Communicate with peers           |
    |<-----------------------------------+
    +-- Accept completed artifact
    +-- Persist snapshot
    +-- Finalize snapshot transition
```

Asynchronous preparation does not imply that every snapshot-related operation is nonblocking. Native persistence, validation and finalization retain their applicable synchronization requirements.

### Snapshot publication reporting

The extended snapshot interface is designed to distinguish between:

- Application preparation success or failure.
- Native snapshot submission.
- Durable snapshot publication.
- Confirmed absence of publication.
- Uncertain publication outcomes.
- In-memory Raft finalization.
- Cancellation and shutdown.
- Recovery-required conditions.

This distinction is particularly important for applications that maintain independently managed persistent recovery artifacts.

An unsuccessful snapshot operation does not necessarily mean that a snapshot was never durably published.

### Runtime reliability improvements

Generic libRaft includes corrections for runtime defects identified during development and qualification.

| Reference | Correction |
|---|---|
| GLR-001 | Corrected invalid role-specific state access during pre-vote processing. |
| GLR-002 | Corrected append retry timer selection. |
| GLR-003 | Corrected request ownership following initial native append submission refusal. |
| GLR-004 | Corrected barrier ownership during overlapping snapshot publication and log truncation. |
| GLR-005 | Corrected incomplete append segment finalization during backend shutdown. |

Additional improvements include compiler diagnostic corrections, test fixture corrections, deterministic transport lifecycle tests and expanded persistence and shutdown regression coverage.

See the project changelog and defect register for detailed information.

## How does Generic libRaft compare to previous versions?

Generic libRaft retains the underlying Raft consensus implementation inherited from its upstream projects while extending selected application and persistence interfaces.

| Capability | Canonical libraft | Cowsql libraft 0.22.1 | Generic libRaft |
|---|---|---|---|
| Raft consensus | Supported | Supported | Supported |
| Leader election | Supported | Supported | Supported |
| Log replication | Supported | Supported | Supported |
| State machine replication | Supported | Supported | Supported |
| Persistent snapshots | Supported | Supported | Supported |
| Snapshot installation | Supported | Supported | Supported |
| Native libuv backend | Supported | Supported | Supported |
| Snapshot preparation | Version-dependent | Legacy snapshot interface | Extended asynchronous continuation |
| Application-managed deferred completion | Version-dependent | Limited by legacy interface | Extended interface |
| Versioned asynchronous capability negotiation | Not part of the Generic API | Not part of the Generic API | Extended v2 interface |
| Detailed snapshot publication outcomes | Existing backend status reporting | Existing backend status reporting | Extended result reporting |
| Independent memory finalization reporting | Not part of the Generic API | Not part of the Generic API | Extended result reporting |
| Generic libRaft runtime corrections | Not applicable | Baseline implementation | Included |
| Existing C API compatibility | Original interface | Upstream interface | Preserved where qualified |

Generic libRaft does not claim to replace or supersede every version of Canonical or Cowsql libraft.

It provides an alternative development direction focused on application-managed snapshot preparation, explicit persistence semantics and reliable operation with large persistent state machines.

Detailed compatibility information is available in the project documentation.

## The GlibRaft API Interface

Generic libRaft retains the established `raft_*` C API naming convention.

Applications can continue to use the existing libraft interfaces for consensus initialization, cluster operation, command submission, state machine management and shutdown.

The extended Generic libRaft API introduces additional interfaces for applications requiring asynchronous snapshot preparation.

### Existing libraft interface

The existing API provides functionality for:

- Raft instance initialization.
- Cluster bootstrap and configuration.
- Consensus startup.
- Command submission.
- Consensus barriers.
- Membership management.
- Leadership and state inspection.
- Snapshot management.
- Instance shutdown.

### Generic libRaft asynchronous snapshot interface

The extended API provides the following functional interfaces:

| Interface | Purpose |
|---|---|
| `raft_async_snapshot_query_v2()` | Discover supported asynchronous snapshot capabilities. |
| `raft_set_async_snapshot_v2()` | Register application-managed asynchronous snapshot operations. |
| `raft_async_snapshot_complete_v2()` | Report completion of an accepted snapshot preparation request. |
| `raft_io_register_snapshot_put_v2()` | Register a backend capable of reporting detailed snapshot publication outcomes. |

The earlier experimental asynchronous snapshot interface is retained for compatibility.

### Application snapshot lifecycle

An application using the extended asynchronous snapshot interface follows a coordinated lifecycle:

1. Initialize a Raft instance.
2. Query the available snapshot capabilities.
3. Register asynchronous snapshot operations.
4. Start the Raft instance.
5. Receive a snapshot preparation request.
6. Capture or pin the corresponding immutable application state.
7. Prepare the snapshot using application-managed workers.
8. Return the completed artifact to the owning Raft event loop.
9. Allow Generic libRaft to persist and finalize the snapshot.
10. Receive the terminal snapshot result.

Generic libRaft manages the consensus and native snapshot lifecycle. The application remains responsible for the integrity, durability and retention of any independently managed recovery data.

### Snapshot publication outcomes

The extended interface distinguishes publication evidence from overall operation success.

| Outcome | Description |
|---|---|
| Not attempted | Native snapshot persistence was not initiated. |
| Known absent | The attempted publication did not establish a valid native recovery artifact. |
| Durable | The native recovery artifact crossed the required durability boundary. |
| Uncertain | Publication may have occurred, but its disposition cannot be established conclusively. |
| Unverified | A compatible backend completed successfully without independently established publication evidence. |

The terminal result also reports in-memory finalization and whether the Raft instance requires recovery before further operation.

### API documentation

Complete function declarations, structure definitions, capability flags, ownership requirements, callback contracts and application examples are provided in the Generic libRaft API documentation.

## Performance objectives

Generic libRaft is designed to improve application responsiveness during snapshot preparation rather than change the fundamental performance characteristics of the Raft consensus algorithm.

Its performance objectives include:

- Reduced event-loop blocking.
- Continued transaction processing during snapshot preparation.
- Improved peer communication responsiveness.
- Reduced interference between snapshot generation and consensus activity.
- Predictable snapshot ownership and recovery behavior.

Performance depends on application workload, snapshot size, storage characteristics, network latency and cluster configuration.

Published benchmark results include their methodology, tested revisions and environmental limitations.

## Building and testing

Generic libRaft is written in C and retains the upstream build infrastructure.

The project includes unit tests, integration tests, randomized consensus tests, native persistence tests and transport lifecycle tests.

Qualification includes normal builds and instrumented builds using AddressSanitizer, UndefinedBehaviorSanitizer and memory leak detection.

Detailed dependency requirements, build instructions and test procedures are available in the project documentation.

## Project documentation

- Getting Started
- Generic libRaft API Reference
- Upstream Differences
- Snapshot Lifecycle and Ownership
- Snapshot Durability and Recovery
- Compatibility
- Runtime Defect Register
- Performance and Benchmarks
- Building and Testing
- Known Limitations
- Contributing

## License and attribution

Generic libRaft preserves the licensing and attribution of its upstream libraft projects, including the applicable upstream linking exception.

See the repository license files for the complete licensing terms.

The project acknowledges the contributions of Canonical, the Cowsql project, the original Raft researchers and all upstream libraft contributors.

## Project philosophy

Generic libRaft is intended to remain a lightweight, maintainable and application-independent distributed consensus library.

Its development prioritizes correctness, persistence integrity, explicit ownership, compatibility and reproducible qualification over unnecessary architectural expansion.
