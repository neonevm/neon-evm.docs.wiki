# Neon Rollup Development Environment: Installation & Setup

The **Neon Rollup** is a solution that performs transaction execution outside layer 1. This guide will be useful in assisting new developers to create their development environment. It's better to try follow this guide step by step.

The development process should run on any modern Linux or Mac system, though this document is based on Ubuntu 20.04 experience.

## Prerequisites

* [Rust, latest stable version](https://www.rust-lang.org)
* [Python 3.x](https://www.python.org/downloads)
* A Chromium-based browser for Metamask and Remix

## Repositories

* [Solana — a blockchain implementation](https://github.com/neonlabsorg/solana)
* [Solana Program Library — a collection of Solana-maintained on-chain programs](https://github.com/solana-labs/solana-program-library)
* [Proxy Server](https://github.com/neonlabsorg/proxy-model.py)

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

## Setup and launch Solana Cluster

Solana Cluster is a set of validators that work together to serve client transactions and maintain the integrity of the ledger. To select a development cluster we should issue the following command:
```
solana config set --url http://localhost:8899
```
By the way, command `solana config get` shows current configuration. Now we can start the local cluster filtering out unneeded logging output:
```
export RUST_LOG='solana=error,solana_runtime::message_processor=trace'
export NDEBUG=1
./run.sh 2>&1 | grep -v 'Program Vote111111111111111111111111111111111111111'
```

## Setup and launch the proxy server

The `proxy server` enables `Metamask` to work with Solana seamlessly. Current version is written in Python and requires some packages to be installed with `pip3`: `web3`, `typing-extensions`, `ecdsa`, `pysha3`, `eth-keys`, `rlp` and `solana`. Now we can start it:
```
python3 -m proxy --hostname 127.0.0.1 --port 9090 --enable-web-server --plugins proxy.plugin.SolanaProxyPlugin --num-workers=1
```

## Using the Solana Cluster

Now we have got all needed instruments to use and develop on Solana. We will try several possibilities here to check and prove out setup is working and sane.

### Solana Accounts

Solana account is a persistent file addressed by public key. To create new account we'll try the following command:
```
solana-keygen pubkey
```
It generates a secret key which is stored somewhere, in this case in file `~/.config/solana/id.json`, and shows corresponding public key which serves as the address of an account, for instance, `3CMCRJieHS3sWWeovyFyH4iRyX4rHf3u2zbC5RCFrRex`.

We can get some SOLs on this account:
```
solana airdrop 1
```
and check it with
```
solana balance
```

### Deploying Solana programs

Solana programs are something like components or smart contracts, representing a library of methods. To make use of a program we must `deploy` it into the cluster with following command:
```
solana-deploy deploy <path-to>/spl_memo.so 
```
It will deploy a simple example program [memo](https://spl.solana.com/memo). The output of deploy is a *program id*:
```
{"programId":"6Xazu21Qa1SLk1RN5594uz4tDJr6gMhr2ykCD8CF29gw"}
```
We can deploy any other program, say, `spl_token.so` and `evm_loader.so` (which will be needed to test the proxy).

### Using Solana programs

A program is ready to use after successful deploy (see the cluster logs). For instance, we can write [simple client in Rust to call the memo program](https://github.com/neonlabsorg/neon-evm.docs/wiki/Example:-calling-the-memo-program).

There exists client `spl-token` (can be installed via `cargo install spl-token-cli`) to manage Solana tokens. For instance:

Create token:
```
spl-token create-token
Creating token E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG
Signature: b2XxdqqCAQRYPcx9cwSWaeHrYRPEyP7eKpvczrZKb5miWbwbusdY4hkDa6uqS8u4frE5uYFia84shGzC38zHPC1
```

Check the token supply (sum of all balances):
```
spl-token supply E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG
    0
```

Create a token account:
```
spl-token create-account E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG
Creating account 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S
Signature: 5jL1yTGXRgzb61L2TUYCMqidRUxzScMTqooknGy11x3AZSYTKeewAYxV5xHdf6JcxNLQV1F4htQuKb8FmTghxho8
```

Check balance of an account:
```
spl-token balance 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S
    0
```

Issue some tokens:
```
spl-token mint E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG 100 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S
Minting 100 tokens
  Token: E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG
  Recipient: 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S
Signature: 5JFPs2dmN2GzS9fMSFQheCSCxGTDfxkEoWThLaHn3GTHHrLXkwT5RYeBvtbsTJfNPCpRCFe1FHLag3A21T5g9ZDR
```

Now `supply` and `balance` should show `100`.

Wrap some SOLs in the token:
```
spl-token wrap 1
Wrapping 1 SOL into DJWUuYGEwvbcHVwMrt9iQWx7mwLH3xzaGrDMcDHr1Roz
Signature: 1WcgdAhWsLyDFQ2kVQVPFTiikYfGZV7rwqaqfiDtdkCtG6qdEkAwx9TXsuHFmowCMsu5WMHVNan1ZnVdN75enfF
```

Reverse operation:
```
spl-token unwrap DJWUuYGEwvbcHVwMrt9iQWx7mwLH3xzaGrDMcDHr1Roz
Unwrapping DJWUuYGEwvbcHVwMrt9iQWx7mwLH3xzaGrDMcDHr1Roz
  Amount: 1 SOL
  Recipient: 3CMCRJieHS3sWWeovyFyH4iRyX4rHf3u2zbC5RCFrRex
Signature: FUCoRQdbsFtwKy7o4FFGgr1o4yt9d63kJNkBg97sXruT6H5ZjRNtpa5xAcfpV9zdsy4f6qP3KMScEsAGBvvCRoL
```

Create another token account:
```
spl-token create-account E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG
Creating account cKUvQf6KCzvAYwe9BY7Y4VmVoBqs4dJhX14QzRsZZXD
Signature: 4dhzZfLFSJhThLEAAK78giyx5iGFon3Pw4NKvUkNCkcqHLVinThLe6pAn7ZkSBhqiqWiKWM3Qv2ToNc9bUBAhqLf
```

Transfer some tokens from the first account to the new one:
```
spl-token transfer 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S 50 cKUvQf6KCzvAYwe9BY7Y4VmVoBqs4dJhX14QzRsZZXD
Transfer 50 tokens
  Sender: 6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S
  Recipient: cKUvQf6KCzvAYwe9BY7Y4VmVoBqs4dJhX14QzRsZZXD
```

It reflects in balances:
```
spl-token accounts
Account                                      Token                                        Balance
-------------------------------------------------------------------------------------------------
cKUvQf6KCzvAYwe9BY7Y4VmVoBqs4dJhX14QzRsZZXD  E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG 50
6XX6pJ1BTtDbxK1WK1Mtei2vMsNSz52EcJXX5MHsu96S E4gHUNesScSTYFQ32m1ypZBbu3EuJ7cxUjskiJNviuMG 50
```

### Integrating Remix & Metamask with Solana cluster

The proxy server makes it possible. Export `program id` of the `evm_loader` before start of the proxy:
```
export EVM_LOADER=8feKCS2thKsRUktacbkuArM7t4U5vmNt9GSJVHzPg86A
```

Setup **Metamask** (in Chromium) to connect to the proxy:

[[images/metamask-setup-custom-network.png]]

Open Remix (also in Chromium) and select "Injected Web3" environment. Now it should be able to deploy and call smart contracts in our EVM in Solana:

[[images/remix-setup-web3-provider.png]]
