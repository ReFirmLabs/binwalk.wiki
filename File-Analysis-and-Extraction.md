## Usage

Binwalk makes it easy to analyze a file's contents and extract additional files embedded inside:

```bash
# Scan a file's contents
binwalk /tmp/firmware.bin
```

```bash
# Scan and extract a file's contents
binwalk -e /tmp/firmware.bin
```

```bash
# Scan and recursively extract a file's contents
binwalk -Me /tmp/firmware.bin
```

> [!TIP]
> Use the `--include` and `--exclude` arguments to include or exclude specific signatures by name:
>
> ```
> binwalk --exclude=jpeg,png,gif /tmp/firmware.bin
> ```
>
> The signature names are displayed under the `Signature Name` column of the [signature list](../Supported-Signatures).

## Output

Results are color-coded to indicate confidence:

![](https://github.com/ReFirmLabs/binwalk/blob/master/images/output.png)

#### _Green_

> High confidence; both file metadata and at least some portions of the file data were checked for accuracy

#### _Yellow_

> Medium confidence; a reasonable amount of validation/sanity-checking was performed on the file metadata

#### _Red_

> Low confidence; the "magic bytes" for the reported file type were identified, but little-to-no additional validation was performed