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

## System Dependencies
Make sure your system has the following packages installed: `libssl-dev` `libudev-dev` `pkg-config` `zlib1g-dev` `llvm` `clang`. Ubuntu users should issue `sudo apt install <list-of-packages>` command to install all of them.

## Linux File Number Limit
Linux systems limit the number of file descriptors that any one process may open. Solana requires much more files open than default Linux permits. So we have to change this limit by adding following two lines to the file `/etc/security/limits.conf`:
```
<username> soft nofile 500000
<username> hard nofile 500000
```
and rebooting.

## Building of Solana 1.4.25
Now we use version `1.4.25` of Solana Cluster. Change to the `solana` (cloned from the corresponding repository) directory, checkout branch `v1.4.25-resources` and issue the build command:
```
cargo build --workspace --release
```
It should build all packages in the workspace. The final artifacts will be placed into the target/release directory.

## PATH
Some programs must be located in the system PATH. They include `solana` — the Solana CLI utility, `solana-keygen`, `emulator` (see later) and `spl-token`. Linux users may place these programs into `~/.local/bin`, for example.

## Versions of the Solana CLI utility
Temporarily we must use different versions of the Solana CLI utility (executable `solana`) for different purposes. Version `1.4.25` should be used for deploy (see later) only: rename it to `solana-deploy`. Version `1.4.4` should be used as the "main" `solana` for Solana cluster `1.4.25`. Build it in the branch `develop` separately and place in the PATH as just `solana`.

## Building of Solana Program Library
On-chain Solana programs should be built into eBPF (another virtual machine) bytecode.