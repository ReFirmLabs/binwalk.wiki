> [!NOTE]
> The following assumes you are running an Ubuntu, or similar, operating system.
> 
> The `sudo apt` commands may be different depending on your system.

## Step 1

Install docker:

```bash
sudo apt install docker.io
```

## Step 2

Download binwalk:

```bash
sudo apt install git
git clone https://github.com/ReFirmLabs/binwalk
```
## Step 3

Build the docker image:

```bash
cd binwalk
sudo docker build -t binwalk .
```

> [!TIP]
> `sudo docker run -t -v .:/home/appuser binwalk ./firmware.bin`