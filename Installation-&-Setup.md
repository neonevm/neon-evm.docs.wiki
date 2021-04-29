# Neon Rollup Development Environment: Installation & Setup

The **Neon Rollup** is a solution that performs transaction execution outside layer 1. This guide will be useful in assisting new developers to create their development environment.

The development process should run on any modern Linux or Mac system, though this document is based on Ubuntu 20.04 experience.

## Prerequisites
* [Rust, latest stable version](https://www.rust-lang.org)
* [Python 3.x](https://www.python.org/downloads)
* A Chromium-based browser for Metamask and Remix

## Repositories
* [Solana — a blockchain implementation](https://github.com/neonlabsorg/solana)
* [Solana Program Library — a collection of Solana-maintained on-chain programs](https://github.com/solana-labs/solana-program-library)

## Documentation
Solana has excellent [documentation](https://docs.solana.com). Here is a list of several topics related to this guide:
* [What is Solana?](https://docs.solana.com/introduction)
* [CLI reference](https://docs.solana.com/cli)
* [How to work with wallets](https://docs.solana.com/wallet-guide)
* [Solana Program Library](https://spl.solana.com)

## System Dependencies
Make sure your system has the following packages installed: `libssl-dev` `libudev-dev` `pkg-config` `zlib1g-dev` `llvm` `clang`. Ubuntu users should issue `sudo apt install <list-of-packages>` command to get them all.

## Linux File Number Limit
Linux systems limit the number of file descriptors that any one process may open. Solana requires much more than typical Linux system permits. So we have to increase this limit by adding following two lines to the file `/etc/security/limits.conf`:
```
<username> soft nofile 500000
<username> hard nofile 500000
```
and rebooting. Make sure to replace `<username>` with your actual user name in the system.

## Building Solana 1.4.25
Currently we are using version `1.4.25` of Solana Cluster. Change to `solana` (cloned from the corresponding repository) directory, checkout branch `v1.4.25-resources` and issue the build command:
```
cargo build --workspace --release
```
It should build all packages in the workspace. The final artifacts will be placed into the `target/release` directory.

## PATH
Some programs must be located in the system PATH. They include `solana` — the Solana CLI utility, `solana-keygen`, `solana-deploy` (see later), `emulator` (see later), `spl-token` (see later) and `cargo-build-bpf` (see later). Linux users may place these programs into `~/.local/bin`, for example.

## Versions of the Solana CLI utility
Temporarily we must use different versions of the Solana CLI utility (executable `solana`) for different purposes. Version `1.4.25` should be used for deploy (see later) only: rename it to `solana-deploy`. Version `1.4.4` should be used as the "main" `solana` for Solana cluster `1.4.25`. Build it in the branch `develop` separately and place in the PATH as just `solana`. All versions will be unified after upgrade to the latest version of Solana.

## Building BPF compiler
On-chain Solana programs should be built into eBPF (another virtual machine) bytecode. There exists BPF compiler which should be build in yet another version of Solana repository: https://github.com/solana-labs/solana (branch `v1.6`). In the working copy of this repository change to `sdk/solana-build-bpf` directory and build it:
```
cargo build --release
```
The resulting artifact `target/release/cargo-build-bpf` should be placed in the PATH.

## Building Solana Program Library
Now that we have got BPF compiler, we can build Solana programs. Change to `solana-program-library` directory (cloned from the corresponding repository), get `rust-evm` with `git submodule update --init` command and build all the programs:
```
cargo-build-bpf --bpf-sdk <path-to-solana_v1.6>/sdk/bpf
```
The final artifacts (`*.so` files) will be placed into the `target/deploy` directory. Each program (it's bytecode) is wrapped into a shared library. We are interested in `spl_memo.so` (simple example), `spl_token.so` (support of custom tokens) and `evm_loader.so` (support of EVM).

## Building emulator
The `emulator` is utility to emulate method calls of Ethereum smart contracts loaded to Solana network and show used contracts. It will be necessary for another components of the system. Change to `solana-program-library/evm_loader/emulator` directory and build:
```
cargo build --release
```
The resulting artifact `target/release/emulator` should be placed in the PATH.

## Setup and launch of Solana Cluster
Solana Cluster is a set of validators that work together to serve client transactions and maintain the integrity of the ledger. To select a development cluster we should issue the following command:
```
solana config set --url http://localhost:8899
```
Now we can start the local cluster filtering out unneeded logging output:
```
export RUST_LOG='solana=error,solana_runtime::message_processor=trace'
export NDEBUG=1
./run.sh 2>&1 | grep -v 'Program Vote111111111111111111111111111111111111111'
```