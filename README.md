# PCIe LZ4 Accelerator

A hands-on systems engineering project implementing a QEMU-emulated PCIe accelerator, a Linux kernel driver, and a native userspace interface.

The project explores PCIe device architecture, DMA, asynchronous request processing, MSI-X interrupts, Linux kernel development, and hardware/software interface design.

## Architecture

The system consists of five repositories:

| Repository | Description | Language |
|---|---|---|
| [pcie-lz4-accelerator](https://github.com/cohen-meron/pcie-lz4-accelerator) | Project documentation and coordination | Markdown |
| [qemu-lz4-device](https://github.com/cohen-meron/qemu-lz4-device) | Emulated PCIe device | C |
| [linux-lz4-driver](https://github.com/cohen-meron/linux-lz4-driver) | Linux PCIe driver and UAPI | C |
| [lz4-userspace](https://github.com/cohen-meron/lz4-userspace) | Native userspace client | C++17 |
| [lz4-validation](https://github.com/cohen-meron/lz4-validation) | Integration tests and benchmarks | Python |

## Key Features

- QEMU-emulated PCIe device with a BAR0 register interface.
- DMA-based submission and completion queues.
- MSI-X interrupt handling and interrupt coalescing.
- Linux PCI driver with coherent DMA buffer management.
- Userspace memory mapping and ioctl interface.
- Asynchronous request execution.
- LZ4 Block compression and decompression.
- Device reset, recovery, and error handling.
- Automated integration testing and performance benchmarking.

## Architecture Specification

See [Architecture v1.0](docs/architecture/architecture-v1.0.md).

## Project Status

The project foundation and shared hardware specification are established.
The QEMU PCIe device skeleton and BAR0 register model are implemented.

**Completed:**
- Issue #1: Create implementation repositories.
- Issue #2: Define shared hardware and UAPI headers.
- Issue #4: Implement PCIe device skeleton.
- Issue #5: Implement BAR0 register model — 18 QTests passing.

**Current milestone:** QEMU Device Implementation.

Implementation is organized into four milestones:

1. Project Foundation
2. QEMU Device Implementation
3. Linux Driver and Userspace
4. Functionality, Recovery and Validation

See the [GitHub Milestones](../../milestones) for implementation progress.

## Testing Strategy

| Component | Framework |
|---|---|
| QEMU device | QTest |
| Linux driver | KUnit |
| C++ userspace | GoogleTest |
| Python validation | pytest |

## License

MIT
