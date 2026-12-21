# Technical Documentation

## System Architecture

The underlying native runtime is provided by NXNative.
Our work focuses on macOS integration and local validation.

```mermaid
flowchart TD
    A[Local Game Data] --> B[NXNative Runtime]
    B --> C[Native ARM64 Execution]
    B --> D[Metal Graphics]
    C --> E[Apple M4 CPU]
    D --> F[Apple M4 GPU]
    G[macOS Application Bundle] --> B
```

## Testing Environment

- MacBook Pro with Apple M4.
- 10-core CPU.
- 16 GB unified memory.
- ARM64 architecture.
- Metal graphics API.

## Engineering Workflow

1. Identify the supported upstream runtime.
2. Prepare the local macOS development environment.
3. Validate the runtime configuration.
4. Prepare local graphics resources and shader caches.
5. Validate application startup.
6. Perform local gameplay testing.
7. Preserve the working configuration.

## Technical Validation

The game was successfully launched and tested locally
on an Apple M4 MacBook Pro.

The integration uses NXNative rather than the Vulkan
and MoltenVK workflow documented in Wonder macOS Build.

## Upstream Information

- Project: NXNative
- Developer: seedds
- License: MIT
- Repository: https://github.com/seedds/nxnative
- Inspected local revision: 79fd89b

## Limitations

- Full gameplay completion has not been validated.
- Formal frame-time benchmarks are pending.
- Cross-device compatibility remains unverified.
- Exact original build revision remains unconfirmed.
- Clean-install reproduction testing is pending.

## Distribution Policy

No proprietary game data, encryption keys, firmware,
generated game executables or complete playable
applications are distributed through this repository.
