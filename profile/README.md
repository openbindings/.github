![One interface. Any binding. A single operation with three alternative bindings.](./header.png)

# OpenBindings

Describe what a service does separately from how you access it.

Imagine a task tracker that offers `createTask` over HTTP and through a command-line
tool. An OpenBindings interface document (OBI) can describe the operation once,
then record how each binding carries it out. A caller can inspect the inputs and
outputs before choosing a way to call it.

- **Read an interface.** Start with the [echo example](https://github.com/openbindings/spec/blob/release/0.2/examples/minimal.obi.json) in the [working draft](https://github.com/openbindings/spec/tree/release/0.2).
- **Try it locally.** The [CLI walkthrough](https://github.com/openbindings/ob/blob/release/0.2/docs/getting-started.md) takes you from an API description to a call.
- **Build an integration.** Use the [Rust and TypeScript SDK](https://github.com/openbindings/sdk) or explore [shared contracts](https://github.com/openbindings/interfaces) that independent tools can adopt.

The [published 0.1.0 specification](https://github.com/openbindings/spec/blob/main/versions/0.1.0/openbindings.md)
and the 0.2 working draft differ. Match the examples and tools to the version you use.

[Endpin](https://endpin.co/) created OpenBindings and continues to develop the specification and tools. The project has [its own governance](https://github.com/openbindings/spec/blob/main/GOVERNANCE.md) and welcomes independent implementations, proposals and contributions.
