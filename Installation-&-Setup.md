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

## Dependencies
Make sure your system has the following packages installed: `libssl-dev` `libudev-dev` `pkg-config` `zlib1g-dev` `llvm` `clang`. Ubuntu users should issue `sudo apt install <list-of-packages>` command to install all of them.