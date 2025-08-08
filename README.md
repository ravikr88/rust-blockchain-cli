# ⛓ Rust Blockchain CLI

A simple **Command-Line Blockchain** implementation in Rust.  
This project demonstrates the basic concepts of blockchain technology, including transactions, mining, proof-of-work, rewards, and adjustable difficulty — all from the terminal.

---

## 📌 Features

- Create a new blockchain with a custom **miner address** and **difficulty**.
- Add **new transactions** between addresses.
- **Mine blocks** to validate transactions and earn rewards.
- Change mining **difficulty** at runtime.
- Change **block rewards** at runtime.
- Simple **text-based menu interface**.

---

## 🛠 Requirements

- **Rust** (latest stable version recommended)  
  Install Rust using [rustup](https://www.rust-lang.org/tools/install):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

# 📂 Project Structure

```
├── src
│ ├── main.rs # CLI interface and user input handling
│ ├── blockchain.rs # Blockchain data structures and logic
│
├── Cargo.toml # Rust dependencies & project config
└── README.md # This file
```

# 🚀 How to Run

## 1️⃣ Clone the repository

```
git clone https://github.com/ravikr88/rust-blockchain-cli.git

cd rust-blockchain-cli
```

## 2️⃣ Build the project

```
cargo build
```

3️⃣ Run the blockchain CLI

```
cargo run
```

# 📖 Usage Guide

1. Start the program

When you run the program, you’ll be asked for:
• Miner Address → Your wallet address to receive mining rewards.
• Difficulty → Number of leading zeros in the proof-of-work hash.(keep difficulty 2 for faster hashing)

```
input a miner address: Alice
Difficulty: 2
generating genesis block!
```

2. Menu Options

After setup, the menu will appear:

```
Menu
1) New Transaction
2) Mine block
3) Change Difficulty
4) Change Reward
0) Exit
```

1. New Transaction
   • Prompts for sender, receiver, and amount.
   • Adds the transaction to the blockchain’s pending pool.

Example:

```
enter sender address: Bob
enter receiver address: Alice
Enter amount: 50
transaction added
```

2. Mine Block
   • Processes pending transactions.
   • Adds a new block to the chain.
   • Awards the miner with the current reward.

Example:

```
Generating block
Block generated successfully
```

3. Change Difficulty
   • Updates the proof-of-work difficulty level.

4. Change Reward
   • Updates the mining reward amount.

5. Exit
   • Ends the program.

# 🧠 How It Works

• Blockchain: A list of blocks containing transactions, timestamps, and hashes.
• Mining: Uses Proof-of-Work by finding a hash that meets the difficulty target.
• Reward: Given to the miner when a new block is successfully mined.
• Transactions: Stored in pending state until included in a mined block.

#📌 Example Run

```
input a miner address: Alice
Difficulty: 3
generating genesis block!
Menu
1) New Transaction
2) Mine block
3) Change Difficulty
4) Change Reward
0) Exit
Enter your choice: 1
enter sender address: Bob
enter receiver address: Alice
Enter amount: 10
transaction added
Enter your choice: 2
Generating block
Block generated successfully
```

```
+----------------+      +----------------+      +----------------+
|    Block 0     | ---> |    Block 1     | ---> |    Block 2     |
| Genesis Block  |      | Transactions   |      | Transactions   |
| Prev: 00000000 |      | Prev: a1b2c3d4 |      | Prev: e5f6g7h8 |
| Hash: a1b2c3d4 |      | Hash: e5f6g7h8 |      | Hash: i9j0k1l2 |
+----------------+      +----------------+      +----------------+
```

# 📜 License

This project is open-source under the MIT License.
