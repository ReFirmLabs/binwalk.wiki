### Adding Signatures to Binwalk

Custom signatures can be added to binwalk either through a custom signature file specified on the command line via the [--magic](https://github.com/devttys0/binwalk/wiki/Usage#magic) option, or by adding them to your `$HOME/.binwalk/magic/binwalk` file.

### Creating a Simple Signature

Binwalk uses the [magic file format](http://linux.die.net/man/5/magic) and is mostly compatible with those created for the UNIX file utility. This makes creating, customizing and sharing signatures very easy.

To understand the basic format of a signature, let's create a new signature for a fictitious firmware header. The header structure is:

```c
struct header
{
   char magic[4];        //Magic bytes are: 'SIG0'
   char description[12];
   int32_t header_size;
   int32_t image_size;
   int32_t creation_date;
};
```

The resulting magic signature for this header format looks like:

```
0    string    SIG0     SIG0 firmware header,
>4   string    x        description: "%s",
>16  lelong    x        header size: %d,
>20  lelong    x        size: %d,
>24  ledate    x        date: %s
```

There are four columns for each line:

* The first column is the data offset.
* The second column is the data type.
* The third column is the expected data (`x` if you want the data to be interpreted for display).
* The fourth column is the text and optional data formatting to display.

The first line of any signature contains the actual "magic bytes" which uniquely identify that signature.

The greater than sign `>` at the beginning of a signature line indicates that that line should only be processed if the first line has been matched.

**WARNING:** Note the use of double quotes around the description string pulled from the header. **It is strongly recommended that any text from the target file be wrapped in double quotes** to avoid unintended keyword interpretation. For example, if the signature description was not wrapped in double quotes and also happened to contain the text `invalid`, then the result would be considered invalid by binwalk and by default would not be displayed (see the Signature Validation section below).

### Signature Validation

Binwalk allows you to build false positive detection directly into your magic signature by testing for known bad values and printing the text 'invalid' if those tests are matched.

For example, in our fictitious header signature above it would not make sense for the firmware size to be zero or a negative value. We can help filter out false positives by simply printing `invalid` if the size value is less than 1:

```
0    string    SIG0     SIG0 firmware header,
>4   string    x        description: "%s",
>16  lelong    x        header size: %d,
>20  lelong    <1       invalid
>20  lelong    x        size: %d,
>24  ledate    x        date: %s
```

### Special Keywords

Binwalk supports several optional keywords which give signatures additional control over the scan process. The most commonly used are:

* file-name
* file-size
* jump-to-offset
* offset-adjust

The `file-name` keyword specifies the original name of the target file. The argument given for this keyword is used as the name of the file to be extracted if extraction is enabled.

The `file-size` keyword specifies the size of the file. The argument given for this keyword is used to determine the size of the file to be extracted if extraction is enabled.

The argument given for the `jump-to-offset` keyword allows a signature to specify an offset at which binwalk should continue scanning, relative to its current position in the target file.

The `offset-adjust` keyword instructs binwalk to adjust the reported offset at which the signature was found. The keyword argument may be a positive or negative number of bytes, and is most commonly used when a file signature does not start at an offset of 0, as required by binwalk.

All keywords must be enclosed in braces `{}`. Those keywords which require arguments (`file-name`, `file-size`, `jump-to-offset`) should be followed by a colon `:` and the required argument. 

Our fictitious firmware signature for example, contains a header size field which specifies the size of the header. It generally wouldn't make sense to scan for additional files in the header, so we can tell binwalk to skip to the end of the header and continue the scan from there:

```
0    string    SIG0     SIG0 firmware header,
>4   string    x        description: "%s",
>16  lelong    x        header size: %d,
>20  lelong    <1       invalid
>20  lelong    x        size: %d,
>24  ledate    x        date: %s
>16  lelong    x        {jump-to-offset:%d}
```

If our signature string ("SIG0") was not located at the very beginning of the firmware header, but actually started 12 bytes into the header, we could use the `offset-adjust` keyword to adjust the reported location back by 12 bytes:

```bash
0    string    SIG0     SIG0 firmware header,{offset-adjust:-12}
>4   string    x        description: "%s",
>16  lelong    x        header size: %d,
>20  lelong    <1       invalid
>20  lelong    x        size: %d,
>24  ledate    x        date: %s
>16  lelong    x        {jump-to-offset:%d}
```