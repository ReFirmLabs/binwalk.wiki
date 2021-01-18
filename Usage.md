<a name="signature"></a>
### -B, --signature
This performs a signature analysis of the specified files; if no other analysis options are specified, this is the default.

Use this option when you wish to combine the signature analysis with additional analyzers, such as [--entropy](#entropy):

```bash
$ binwalk --signature firmware.bin

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
0         	0x0       	DLOB firmware header, boot partition: "dev=/dev/mtdblock/2"
112       	0x70      	LZMA compressed data, properties: 0x5D, dictionary size: 33554432 bytes, uncompressed size: 3797616 bytes
1310832   	0x140070  	PackImg section delimiter tag, little endian size: 13644032 bytes; big endian size: 3264512 bytes
1310864   	0x140090  	Squashfs filesystem, little endian, version 4.0, compression:lzma, size: 3264162 bytes,  1866 inodes, blocksize: 65536 bytes, created: Tue Apr  3 04:12:22 2012
```
***

<a name="raw"></a>
### -R, --raw=&lt;string&gt;
This allows you to search the specified file(s) for a custom string. The search string can include escaped octal and/or hexadecimal values.

Use this option when you need to search for a custom sequence of raw bytes:

```bash
$ binwalk -R "\x00\x01\x02\x03\x04" firmware.bin

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
377654    	0x5C336   	Raw string signature
```
***

<a name="opcodes"></a>
### -A, --opcodes

This instructs binwalk to search the specified file(s) for executable opcodes common to a variety of CPU architectures. Note that some opcode signatures are short and thus are prone to producing false positive results.

Use this when you need to locate executable code in a file, or if you need to determine the architecture of a executable file:

```bash
$ binwalk -A firmware.bin

DECIMAL         HEX             DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
268             0x10C           MIPS instructions, function prologue
412             0x19C           MIPS instructions, function prologue
636             0x27C           MIPS instructions, function prologue
812             0x32C           MIPS instructions, function epilogue
920             0x398           MIPS instructions, function epilogue
948             0x3B4           MIPS instructions, function prologue
1056            0x420           MIPS instructions, function epilogue
1080            0x438           MIPS instructions, function prologue
1356            0x54C           MIPS instructions, function epilogue
1392            0x570           MIPS instructions, function prologue
1836            0x72C           MIPS instructions, function epilogue
2012            0x7DC           MIPS instructions, function prologue
2260            0x8D4           MIPS instructions, function epilogue
2512            0x9D0           MIPS instructions, function prologue
2552            0x9F8           MIPS instructions, function epilogue
```
***

<a name="magic"></a>
### -m, --magic=&lt;file&gt;

Load an alternate magic signature file instead of the default.

Use this if you have a [custom magic signature file](https://github.com/devttys0/binwalk/wiki/Signature-File-Format/) containing signatures you want to search for:

```bash
$ binwalk -m ./foobar.mgc firmware.bin

DECIMAL         HEX             DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
268             0x10C           Foobar
412             0x19C           Foobar
636             0x27C           Foobar
```
***

<a name="dumb"></a>
### -b, --dumb

Disables "smart" signature matching.

Useful when smart signature keywords in false positive signatures cause other valid signatures to be missed (e.g., via the jump-to-offset keyword):

```bash
$ binwalk -b firmware.bin
```
***

<a name="invalid"></a>
### -I, --invalid

Displays all results, even those marked as invalid.

Useful if you think that binwalk is treating a valid file as invalid, but can produce a lot of garbage output:

```bash
$ binwalk -I firmware.bin
```
***


<a name="exclude"></a>
### -x, --exclude=&lt;filter&gt;

Excludes signatures that match the specified exclude filter. Filters are lower-case regular expressions; multiple filters may be specified.

Magic signatures whose first line matches the specified filter will not be loaded at all; thus, the use of this filter can help decrease signature scan times.

Useful for excluding unneeded or uninteresting results:

```bash
$ binwalk -x 'mach-o' -x '^hp' firmware.bin # exclude HP calculator and OSX mach-o signatures
```
***

<a name="include"></a>
### -y, --include=&lt;filter&gt;

Includes only signatures that match the specified include filter. Filters are lower-case regular expressions; multiple filters may be specified.

Only magic signatures whose first line matches the specified filter will be loaded; thus, the use of this filter can help decrease signature scan times.

Useful when searching only for specific signatures or types of signatures:

```bash
$ binwalk -y 'filesystem' firmware.bin # only search for filesystem signatures
```
***

<a name="disasm"></a>
### -Y, --disasm

Attempts to identify the CPU architecture of executable code contained in a file using the capstone disassembler.

Specifying [--verbose](#verbose) with this scan will additionally print the disassembled instructions.

Generally more robust than the simple signature analysis performed by [--opcodes](#opcodes), but supports fewer architectures:

```bash
$ binwalk --disasm firmware.bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
428           0x1AC           MIPS executable code, 32/64-bit, little endian, at least 750 valid instructions
```
***

<a name="minsn"></a>
### -T, --minsn

Set the minimum number of consecutive instructions for a [--disasm](#disasm) result to be considered valid. The default is 500 instructions:

```bash
$ binwalk --minsn=1200 -Y firmware.bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
428           0x1AC           MIPS executable code, 32/64-bit, little endian, at least 1250 valid instructions
```
***

<a name="continue"></a>
### -k, --continue

Instruct [--disasm](#disasm) to not stop at the first result:

```bash
$ binwalk --continue -Y firmware.bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
428           0x1AC           MIPS executable code, 32/64-bit, little endian, at least 1250 valid instructions
1048576       0x100000        MIPS executable code, 32/64-bit, little endian, at least 1250 valid instructions
...
```
***

<a name="entropy"></a>
### -E, --entropy

Performs an entropy analysis on the input file(s), prints raw entropy data and generates entropy graphs.

Entropy analysis can be combined with [--signature](#signature), [--raw](#raw), or [--opcodes](#opcodes) for a better understanding of the target file(s).

Useful for identifying sections of interesting data that a signature scan may have missed:

```bash
$ binwalk -E firmware.bin
DECIMAL       HEXADECIMAL     ENTROPY
--------------------------------------------------------------------------------
0             0x0             Rising entropy edge (0.983751)
1155072       0x11A000        Falling entropy edge (0.000000)
1181696       0x120800        Rising entropy edge (0.990546)
3780608       0x39B000        Falling entropy edge (0.000000)
```

When combined with the [--verbose](#verbose) option, the raw entropy calculated for each data block is printed:
 
```bash
$ binwalk -E --verbose firmware.bin

DECIMAL         HEX             ENTROPY ANALYSIS
--------------------------------------------------------------------------------
0               0x0             0.964914
1024            0x400           0.978591
2048            0x800           0.973048
3072            0xC00           0.976195
4096            0x1000          0.976072
5120            0x1400          0.976734
6144            0x1800          0.976861
7168            0x1C00          0.972385
8192            0x2000          0.972518
...
```

**PYTHON API WARNING:** The graphing module used by binwalk ([pyqtgraph](http://www.pyqtgraph.org/)) invokes `os._exit` upon completion; this is apparently necessary to handle various QT issues. When running binwalk from the command line, entropy analysis is always done last, causing little worry. However, if invoking entropy analysis via the API, be sure to disable graphing ([--nplot](#nplot)) to prevent your script from exiting prematurely.
***

<a name="save"></a>
### -J, --save

Automatically saves the entropy plot generated by [--entropy](#entropy) to a PNG file instead of displaying it.

```bash
$ binwalk --save -E firmware.bin
```
***

<a name="nlegend"></a>
### -Q, --nlegend

Omits the legend from the entropy plot(s) generated by [--entropy](#entropy):

```bash
$ binwalk --entropy -Q firmware.bin
```
***

<a name="nplot"></a>
### -N, --nplot

Disables graphical entropy plots for the [--entropy](#entropy) scan.

```bash
$ binwalk --entropy -N firmware.bin
```
***

<a name="high"></a>
### -H, --high=&lt;float&gt;

Sets the rising edge entropy trigger level. Only valid when used with [--entropy](#entropy).
The specified value should be between 0 and 1:

```bash
$ binwalk --entropy -H .9 firmware.bin
```
***

<a name="low"></a>
### -L, --low=&lt;float&gt;

Sets the falling edge entropy trigger level. Only valid when used with [--entropy](#entropy).
The specified value should be between 0 and 1:

```bash
$ binwalk --entropy -L .3 firmware.bin
```
***
<a name="hexdump"></a>
### -W, --hexdump

Performs a hex dump of the input file(s) and color-codes bytes as follows:

<ul>
	<li><a href="#green">Green</a> - These bytes were the same in all files</li>
	<li><a href="#red">Red</a>   - These bytes were different in all files</li>
	<li><a href="#blue">Blue</a>  - These bytes were only different in some files</li>
</ul>

Any arbitrary number of files may be diffed; additional useful options are [--block](#block), [--offset](#offset), [--length](#length) and [--terse](#terse):

```bash
$ binwalk -W --block=8 --length=64 firmware1.bin firmware2.bin firmware3.bin
```

Note: if you need to page the output install the `most` utility since it better supports paging of colorized output.
***

<a name="green"></a>
### -G, --green

Only display lines that contain green bytes during a [--hexdump](#hexdump):

```bash
$ binwalk -W --green firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="red"></a>
### -i, --red

Only display lines that contain red bytes during a [--hexdump](#hexdump):

```bash
$ binwalk -W --red firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="blue"></a>
### -U, --blue

Only display lines that contain blue bytes during a [--hexdump](#hexdump):

```bash
$ binwalk -W --blue firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="terse"></a>
### -w, --terse

When performing a [--hexdump](#hexdump), only display a hex dump of the first file.

Useful when diffing many files that don't all fit on the screen:

```bash
$ binwalk -W --terse firmware1.bin firmware2.bin firmware3.bin
```
***


<a name="extract"></a>
### -e, --extract

Loads common [--dd](#dd) extraction rules from a [predefined file](https://github.com/ReFirmLabs/binwalk/blob/master/src/binwalk/config/extract.conf) and user-specific rules from `~/.config/binwalk/config/extract.conf`.

```bash
$ binwalk -e firmware.bin
```
***

<a name="dd"></a>
### -D, --dd=&lt;type[:ext[:cmd]]&gt;

Extracts files identified during a [--signature](#signature) scan. Multiple --dd options may be specified.

<ul>
	<li><strong>type</strong> is a *lower case* string contained in the signature description (regular expressions are supported)</li>
	<li><strong>ext</strong> is the file extension to use when saving the data disk (default none)</li>
	<li><strong>cmd</strong> is an optional command to execute after the data has been saved to disk</li>
</ul>

By default, the file name is the hexadecimal offset where the signature was found, unless an alternate file name is specified in the signature itself.

The following example demonstrates specifying an extraction rule using the --dd option that will extract any signature that contains the string 'zip archive' with a file extension of 'zip', and subsequently execute the 'unzip' command. Additionally, PNG images are extracted as-is with a 'png' file extension.

Note the use of the '%e' placeholder. This placeholder will be replaced with the relative path to the extracted file when the unzip command is executed:

```bash
$ binwalk -D 'zip archive:zip:unzip %e' -D 'png image:png' firmware.bin
```
***

<a name="matryoshka"></a>
### -M, --matryoshka

This option will recursively scan extracted files during a [--signature](#signature) scan. Only valid when used with [--extract](#extract) or [--dd](#dd).

```bash
$ binwalk -e -M firmware.bin
```
***

<a name="directory"></a>
### -C, --directory=&lt;str&gt;

Set the output directory for extracted data (default: current working directory).

Only applicable when used with the [--extract](#extract) or [--dd](#dd) options:

```bash
$ binwalk -e --directory=/tmp firmware.bin
```
***

<a name="depth"></a>
### -d, --depth=&lt;int&gt;

Limit the [--matryoshka](#matryoshka) recursion depth. By default, the depth is set to 8.

Only applicable when used with the [--matryoshka](#matryoshka) option:

```bash
$ binwalk -Me -d 5 firmware.bin
```
***

<a name="size"></a>
### -j, --size=&lt;int&gt;

Limit the size of data carved out of the target file(s). By default, there is no size limit.

Only valid when used with [--extract](#extract) or [--dd](#dd).

Note that this option does not limit the size of data extracted / decompressed by external extraction utilities.

Useful when carving or extracting data from large files with limited disk space:

```bash
$ binwalk -e --size=0x100000 firmware.bin
```
***

<a name="rm"></a>
### -r, --rm

Cleans up zero-size files and files that couldn't be processed by extraction utilities during extraction.

Only valid when used with [--extract](#extract) or [--dd](#dd).

Useful for cleaning up false-positive files copied out of the target file(s) during extraction:

```bash
$ binwalk -e -r firmware.bin
```
***

<a name="carve"></a>
### -z, --carve

Performs data carving only, does not execute external extraction utilities.

Only valid when used with [--extract](#extract) or [--dd](#dd).

Useful for when you want to simply carve data from the target file(s), but not automatically extract / decompress that data:

```bash
$ binwalk -e --carve firmware.bin
```
***

<a name="deflate"></a>
### -X, --deflate

Identifies probable raw deflate compressed data streams by brute-force.

Useful for recovering data from files with corrupt/modified/missing headers. May be combined with [--lzma](#lzma).

This scan can be slow, so it is useful to limit the scanned area with [--offset](#offset) and/or [--length](#length):

```bash
$ binwalk --deflate -o 0x100 -l 10000 firmware.bin
```
***

<a name="lzma"></a>
### -Z, --lzma

Identifies probable raw LZMA compressed data streams by brute-force.

Useful for recovering data from files with corrupt/modified/missing headers. May be combined with [--deflate](#deflate).

Due to the various number of LZMA compression options this scan can be very slow, so it is useful to limit the scanned area with [--offset](#offset) and/or [--length](#length):

```bash
$ binwalk --lzma -o 0x100 -l 10000 firmware.bin
```
***

<a name="partial"></a>
### -P, --partial

Only search for compression streams using common compression options. Can significantly improve the speed of [--lzma](#lzma) scans:

```bash
$ binwalk --partial -Z -o 0x100 -l 10000 firmware.bin
```
***

<a name="stop"></a>
### -S, --stop

When used with the [--lzma](#lzma) and/or [--deflate](#deflate) options, this will stop the scan after the first result is displayed:

```bash
$ binwalk --stop -Z firmware.bin
```
***

<a name="length"></a>
### -l, --length=&lt;int&gt;

Sets the number of bytes to analyze in a target file:

```bash
$ binwalk --length=0x100 firmware.bin
```
***

<a name="offset"></a>
### -o, --offset=&lt;int&gt;

Sets the starting offset at which to begin analyzing a target file. A negative offset (distance from End-Of-File) may also be specified:

```bash
$ binwalk --offset=0x100 firmware.bin
```
***

<a name="base"></a>
### -O, --base=&lt;int&gt;

Sets the base address for all printed offsets.
This value will be added to the raw file offset of all printed results:

```bash
$ binwalk --base=0x80001000 firmware.bin
```
***

<a name="block"></a>
### -K, --block=&lt;int&gt;

Sets the block size, in bytes, used during analysis.

When used with [--entropy](#entropy), this determines the size of each block analyzed during entropy analysis.

When used with [--hexdump](#hexdump), this sets the number of bytes displayed per line in the hex output.

```bash
$ binwalk --diff -K 8 firmware1.bin firmware2.bin
```
***

<a name="swap"></a>
### -g, --swap=&lt;int&gt;

Reverses every `n` bytes before scanning them:

```bash
$ binwalk --swap=2 firmware.bin
```
***

<a name="log"></a>
### -f, --log=&lt;file&gt;

Log scan results to the specified file.

Data saved to the log file will be identical to that displayed in the terminal unless [--csv](#csv) is specified.

Data will be saved to the log file even if [--quiet](#quiet) is specified:

```bash
$ binwalk --log=binwalk.log firmware.bin
```
***

<a name="csv"></a>
### -c, --csv

Causes log data to be saved in CSV format. This option is ignored if used with [--cast](#cast) or [--hexdump](#hexdump).

Only valid when combined with the [--log](#log) option:

```bash
$ binwalk --log=binwalk.log --csv firmware.bin
```
***

<a name="term"></a>
### -t, --term

Formats output to the current terminal window width.

Useful for making long line-wrapped output more readable:

```bash
$ binwalk --term firmware.bin

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------
0         	0x0       	DLOB firmware header, boot partition: "dev=/dev/mtdblock/2"
112       	0x70      	LZMA compressed data, properties: 0x5D, dictionary size: 33554432
                        bytes, uncompressed size: 3805904 bytes
1310832   	0x140070  	PackImg section delimiter tag, little endian size: 15741184 bytes; big
                        endian size: 3272704 bytes
1310864   	0x140090  	Squashfs filesystem, little endian, version 4.0, compression:lzma,
                        size: 3268870 bytes,  1860 inodes, blocksize: 65536 bytes, created:
                        Mon Apr 22 04:56:42 2013
```
***

<a name="quiet"></a>
### -q, --quiet

Disables output to stdout.

Most convenient when used with [--log](#log) or verbose scans like [--entropy](#entropy):

```bash
$ binwalk --quiet -f binwalk.log firmware.bin
```
***

<a name="verbose"></a>
### -v, --verbose

Enables verbose output, including target file MD5 and scan timestamp.

If specified twice, output from external extraction utilities will be displayed if [--extract](#extract) has also been specified:

```bash
$ binwalk --verbose firmware.bin

Scan Time:     2013-11-10 21:04:04
Signatures:    265
Target File:   firmware.bin
MD5 Checksum:  6b91cdff1b4f0134b24b7041e079dd3e

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
0         	0x0       	DLOB firmware header, boot partition: "dev=/dev/mtdblock/2"
112       	0x70      	LZMA compressed data, properties: 0x5D, dictionary size: 33554432 bytes, uncompressed size: 3805904 bytes
1310832   	0x140070  	PackImg section delimiter tag, little endian size: 15741184 bytes; big endian size: 3272704 bytes
1310864   	0x140090  	Squashfs filesystem, little endian, version 4.0, compression:lzma, size: 3268870 bytes,  1860 inodes, blocksize: 65536 bytes, created: Mon Apr 22 04:56:42 2013
```
***

<a name="help"></a>
### -h, --help

Displays binwalk help output:

```bash
$ binwalk --help
```
***

<a name="finclude"></a>
### -a, --finclude=&lt;str&gt;

Only scan files whose names match the given regex string. Particularly useful when combined with <a href="#matryoshka">--matryoshka</a> and <a href="#extract">--extract</a>

```bash
$ binwalk -M -e --finclude='\.bin$' firmware.bin
```
***

<a name="fexclude"></a>
### -p, --fexclude=&lt;str&gt;

Do not scan files whose names match the given regex string. Particularly useful when combined with <a href="#matryoshka">--matryoshka</a> and <a href="#extract">--extract</a>

```bash
$ binwalk -M -e --fexclude='\.pdf$' firmware_archive.zip
```
***

<a name="status"></a>
### -s, --status=&lt;int&gt;

Enable the status server on the specified port number. The status server listens on localhost only and prints out human readable ASCII data related to the current scan status. You can connect to it with telnet, netcat, etc.

```bash
$ binwalk --status=8080 firmware_archive.zip
```
***