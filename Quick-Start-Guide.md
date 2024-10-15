## Installation

### Step 1

Install the Rust compiler:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
. $HOME/.cargo/env
```

### Step 2

Download binwalk:

```bash
git clone https://github.com/ReFirmLabs/binwalk
```
### Step 3

Install dependencies:

```bash
sudo ./binwalk/dependencies/ubuntu.sh
```

### Step 4

Compile Binwalk:

```bash
cd binwalk
cargo build --release
```

## Usage

### Scan a file's contents

```bash
./target/release/binwalk /tmp/firmware.bin
```

### Scan and extract a file's contents

```bash
./target/release/binwalk -Me /tmp/firmware.bin
```