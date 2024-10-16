### Scan a file's contents

```bash
binwalk /tmp/firmware.bin
```

### Scan and extract a file's contents

```bash
binwalk -e /tmp/firmware.bin
```

### Scan and recursively extract a file's contents

```bash
binwalk -Me /tmp/firmware.bin
```

### List all supported signatures

```bash
binwalk --list
```

### Generate an entropy graph of a file's contents

```bash
binwalk -E /tmp/firmware.bin
```

> [!NOTE]
> The entropy graph will be saved as a PNG image in your current working directory