# Running Uniswap V2 integration tests

**Uniswap** is a decentralized finance protocol that is used to exchange cryptocurrencies. This guide describes how to build and configure the **Neon Rollup** to be able to execute **Uniswap V2** integration tests. For the time being these tests require specific versions of some components (see details below).

## Prerequisites

* It is assumed that the reader is already familiar with document [Installation & Setup](https://github.com/neonlabsorg/neon-evm.docs/wiki/Installation-&-Setup)
* The integration tests run on `NodeJS` `v12` or higher which should be installed in the system
* The local development **Solana** cluster should be up and active

## Prepare solana-program-library

Clone the project `https://github.com/neonlabsorg/solana-program-library` and switch to commit `8a4e30486e33188ea473bc4ab42762eae4375dc0` (Mar 31, Use recent state for speedup execution). Don't forget to init the EVM: `git submodule update --init`.

## Deploy the EVM Loader

Build the EVM Loader. Make sure the version 1.4.25 of BPF SDK will be used. Change the file `bpf-sdk-install.sh` correspondingly:
```
channel=${1:-v1.4.25}
```
and execute:
```
./do.sh update
./do.sh build evm_loader
```
Directory `target/bpfel-unknown-unknown/release` should contain the resulting `evm_loader.so` file. Deploy it to the Solana cluster (which should be ready at this moment):
```
solana deploy evm_loader.so
```

## Prepare the proxy

Clone the project `https://github.com/neonlabsorg/proxy-model.py` and switch to commit `29029ca04549db0cab16908a9660b0fb9745f781` (Mar 31, Use recent state for speedup execution). Note the chain id will be 111.

## Launch the proxy

Export the EVM Loader program id before starting the proxy (replace the example address with the actual):
```
export EVM_LOADER="Hqg8EZdZZdXr5so55b9zpTUz1g68haMx44sgjqNLP1cK"
```
Start the proxy:
```
python3 -m proxy --hostname 127.0.0.1 --port 9090 --enable-web-server --plugins proxy.plugin.SolanaProxyPlugin --num-workers=1
```

## Prepare Uniswap V2 Core

Clone the project `https://github.com/neonlabsorg/uniswap-v2-core` and switch to the `evm_integration` branch. It will expect `chain_id` = 111. Build the tests (ignoring messages like "gyp ERR!"):
```
yarn install
```

## Run the tests

Now everything should be ready to run the integration tests of **Uniswap V2**:
```
yarn test
```
Individual test suites can be run with following command (replace the example test suite name with needed):
```
node node_modules/mocha/bin/mocha --grep "^UniswapV2Pair"
```

Results of the first test suite:
[[images/uniswap-v2-tests-results.png]]

Results of the second test suite:
[[images/uniswap-v2-tests-results-factory.png]]
