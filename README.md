# SpotOver

SpotOver is a tablet-oriented software development environment designed to support coding for target systems with limited computing resources or Internet access. It separates code editing from resource-intensive development tasks through a distributed client-server architecture.

## Architecture

- **SpotOver Client:** An Android application providing a code editor and an interface for remote development tasks.
- **SpotOver Server:** A Windows-based application responsible for cross-compilation and remote development operations, supporting multiple clients and target environments.

The client and server communicate through sessions to exchange requests, build results, and development information. SpotOver also explores client-to-client communication.

## Development Approach

SpotOver is developed using an AI-assisted approach, often referred to as *vibe coding*, with tools such as ChatGPT and OpenAI Codex to support design, implementation, and iterative refinement.

## Planned Features

The planned features and technology stack reflect the current direction of the project and are subject to change as development progresses.

- Syntax highlighting, syntax checking, and file reference validation.
- Remote cross-compilation, debugging, and testing.
- Target platform and programming language selection.
- PKI-based session security.
- AI-assisted code visualization, summarization, and optimization.
- Customizable editing environment, keyboard shortcuts, connection status, and build logs.

## Technology Stack

| Component | Technology |
| --- | --- |
| Client | Android, Kotlin |
| Server | Windows, Rust |
| Compiler toolchain | LLVM, Clang |
| Virtualization | KVM (Kernel-based Virtual Machine) |

## Project Goal

To make tablet-based software development more practical by leveraging remote computing resources while providing an intuitive development experience.
