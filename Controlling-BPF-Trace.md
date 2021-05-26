# Controlling BPF Trace

During execution the runtime BPF interpreter can be configured to log a trace message for each BPF instruction executed. This can be very helpful for things like pin-pointing the runtime context leading up to a memory access violation.

The trace logs together with the ELF dump can provide a lot of insight.

To turn on BPF interpreter trace messages in a local cluster configure the `solana_rbpf` level in `RUST_LOG` to trace. For example:
```
export RUST_LOG=solana_bpf_loader_program=trace
```

There is additional level of control of this capability. To turn it on create another environment variable `SOLANA_BPF_TRACE_CONTROL` which should point to a configuration file. For example:
```
export SOLANA_BPF_TRACE_CONTROL="/home/user/tmp/bpf-trace.cfg"
```

The control file can contain several settings to change behaviour of BPF tracing without restart of a local cluster. It is re-read before each BPF execution. Here is an example contents of the configuration file:
```
# Comment
enable = true
filter = evm_loader:3CMCRJieHS3sWWeovyFyH4iRyX4rHf3u2zbC5RCFrRex
trace-file = /tmp/trace
new-trace-file-each-execution = true
```

### Enable or disable BPF tracing altogether
For example:
```
enable = true
```
Missing `enable` setting disables the tracing, i.e. defaults to **false**. _Note_: empty control file disables the tracing.

### Filter BPF tracing of a certain program
For example:
```
filter = evm_loader:3CMCRJieHS3sWWeovyFyH4iRyX4rHf3u2zbC5RCFrRex
```
The first part of `filter` setting is arbitrary string to be included to the trace file name. The second part is a program id of interest. Missing `filter` setting passes any program. _Caution_: irrelevant information in the `filter` blocks any tracing.

### Redirect BPF tracing into a file
For example:
```
trace-file = /tmp/trace
```
Missing `trace-file` setting means the tracing will be dumped to the standard output.

### Separate BPF traces of different runs
For example:
```
new-trace-file-each-execution = true
```
Each new BPF trace will be written into a separate file. Names of these files will contain timestamps. Missing `new-trace-file-each-execution` setting causes appending new traces all to a single file (if `trace-file` presents), i.e. defaults to **false**.