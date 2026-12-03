# NetMigo project context

NetMigo is a Go library for working with network devices over SSH. The public API is in `netmigo/netmigo.go`, with device selection in `netmigo/factory`, platform services in `netmigo/service`, and SSH handling in `netmigo/repository`. The separate `cmd/sshdiag` entry point uses `internal/sshdiag`. See the [README](readme.md) for supported platforms, examples, and developer checks.

| Project binding | Value |
| --- | --- |
| Synapse workspace | The shared project designated in the maintainer's private team onboarding handoff |
| Integration guide | [Bring an application to Synapse](https://synapse.arkline.ph/v1/guide) |
| Synapse tool source | [Synapse Workbench](https://github.com/jonelmawirat/synapse-workbench) |
| Application source and tracker | [GitHub repository](https://github.com/jonelmawirat/netmigo) and [GitHub Issues](https://github.com/jonelmawirat/netmigo/issues) |
