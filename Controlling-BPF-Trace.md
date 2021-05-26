During execution the runtime BPF interpreter can be configured to log a trace message for each BPF instruction executed. This can be very helpful for things like pin-pointing the runtime context leading up to a memory access violation.

The trace logs together with the ELF dump can provide a lot of insight.

To turn on BPF interpreter trace messages in a local cluster configure the ```solana_rbpf``` level in ```RUST_LOG``` to trace. For example:

```
export RUST_LOG=solana_bpf_loader_program=trace
```
