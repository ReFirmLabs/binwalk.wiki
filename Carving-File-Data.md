## Data Carving

Binwalk can carve sections of a file to disk using the `--carve` command line argument:

```bash
binwalk --carve test.bin
```

![](https://github.com/ReFirmLabs/binwalk/blob/master/images/carve.png)

This works similarly to the deprecated `--dd='.*'` command line argument, except that it will generate separate files for both known *and* unknown sections of an input file.

> [!TIP]
> The `--carve` argument can be used with or without the `--extract` argument.