This is an example how to send a calling transaction to a Solana program. Addtitional crates `solana-client` and `solana-sdk` are necessary to build this little program. Make sure the absolute file path and Solana addresses are correct in your setup.

```Rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{
    instruction::AccountMeta, instruction::Instruction, message::Message, pubkey::Pubkey,
    signature::Keypair, transaction::Transaction,
};
use std::str::FromStr;

fn main() {
    let url = String::from("http://127.0.0.1:8899");
    let client = RpcClient::new(url);

    let version = client.get_version().unwrap();
    println!("Version {}", version);

    let account = Pubkey::from_str("3CMCRJieHS3sWWeovyFyH4iRyX4rHf3u2zbC5RCFrRex").unwrap();
    let program_id = Pubkey::from_str("6Xazu21Qa1SLk1RN5594uz4tDJr6gMhr2ykCD8CF29gw").unwrap();

    // let data = vec![255, 255, 255, 255, 255];
    let data = String::from("Hello, World!");

    let instruction = Instruction::new(program_id, &data, vec![AccountMeta::new(account, true)]);
    let message = Message::new(std::slice::from_ref(&instruction), None);

    let keyfile_path = "/home/user/.config/solana/id.json";
    let keyfile = std::fs::File::open(keyfile_path).unwrap();
    let keypair_bytes: Vec<u8> = serde_json::from_reader(keyfile).unwrap();
    let keypair = Keypair::from_bytes(&keypair_bytes).unwrap();
    let keypairs = vec![&keypair];

    let (recent_blockhash, _) = client.get_recent_blockhash().unwrap();

    let mut tx = Transaction::new_unsigned(message);
    tx.sign(&keypairs, recent_blockhash);

    client.send_transaction(&tx).unwrap();
}
```

Minimal `Cargo.toml` to build client programs:
```Toml
[package]
name = "memo-client"
version = "0.0.1"
authors = ["NeonLabs Maintainers <maintainers@neonlabs.org>"]
edition = "2018"

[dependencies]
serde_json = "1.0.56"
solana-sdk = { path = "../../solana/sdk", version = "1.4.25" }
solana-client = { path = "../../solana/client", version = "1.4.25" }
```