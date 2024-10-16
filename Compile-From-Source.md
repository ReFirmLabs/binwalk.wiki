> [!NOTE]
> The following assumes you are running Ubuntu, or an Ubuntu-based operating system

### Step 1

Install the Rust compiler:

```bash
sudo apt install curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
. $HOME/.cargo/env
```

### Step 2

Download binwalk:

```bash
sudo apt install git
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

> [!TIP]
> The compiled binary will be located at `binwalk/target/release/binwalk`.
>
> You may copy it to, and run it from, any directory you prefer.