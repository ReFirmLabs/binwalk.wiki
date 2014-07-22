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

<a name="cast"></a>
### -C, --cast</h3>

Cast bytes as common data types (longs, shorts, date fields, etc). Best when used with the [--length](#length) and/or [--offset](#offset) options.

Use the [--include](#include) option to specify the desired data type.

Useful for identifying common firmware header values, such as date and size fields:

```bash
$ binwalk -C --length=64 --include='little endian date' firmware.bin | grep '201'

DECIMAL       HEX             DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
8             0x8             Little Endian Date: Mon Jul 27 05:57:44 2015
10            0xA             Little Endian Date: Mon Dec 9 18:43:50 2013
18            0x12            Little Endian Date: Wed Feb 2 12:48:25 2011
26            0x1A            Little Endian Date: Sat Jul 14 04:40:25 2012
33            0x21            Little Endian Date: Mon Nov 6 19:36:16 2017
```
***

<a name="magic"></a>
### -m, --magic=&lt;file&gt;

Load an alternate magic signature file instead of the default.

Use this if you have a [custom magic signature file](http://binwalk.org/wiki/custom-magic-signatures/) containing signatures you want to search for:

```bash
$ binwalk -m ./foobar.mgc firmware.bin

DECIMAL         HEX             DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
268             0x10C           Foobar
412             0x19C           Foobar
636             0x27C           Foobar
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

<a name="invalid"></a>
### -I, --invalid

Displays all results, even those marked as invalid.

Useful if you think that binwalk is treating a valid file as invalid, but can produce a lot of garbage output:

```bash
$ binwalk -I firmware.bin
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

<a name="entropy"></a>
### -E, --entropy

Performs an entropy analysis on the input file(s), prints raw entropy data and generates entropy graphs.

Entropy analysis can be combined with [--signature](#signature), [--raw](#raw), or [--opcodes](#opcodes) for a better understanding of the target file(s).

Useful for identifying sections of interesting (high entropy) data that a signature scan may have missed:

```bash
$ binwalk -E firmware.bin

DECIMAL         HEX             ENTROPY ANALYSIS
-------------------------------------------------------------------------------------------------------------------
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
***

<a name="heuristic">
### -H, --heuristic

Performs a <a href="http://www.devttys0.com/2013/06/encryption-vs-compression-part-2/">heuristic analysis</a> of data entropy in an attempt to classify high-entropy blocks of data as either compressed or encrypted.

This option implies <a href="#entropy">--entropy</a>.

Useful for generically classifying unknown blocks of high-entropy data:

```bash
$ binwalk -H firmware.bin

DECIMAL   	HEX       	HEURISTIC ANALYSIS
-------------------------------------------------------------------------------------------------------------------
0         	0x0       	Moderate entropy data, best guess: compressed, size: 1282048, 3 low entropy blocks
1311744   	0x140400  	Moderate entropy data, best guess: compressed, size: 3261440, 2 low entropy blocks
```
***

<a name="trigger">
### -a, --trigger

Set the entropy trigger level. This controls the threshold at which entropy is considered "high"; only high entropy data is analyzed during a <a href="#heursitic">--heuristic</a> scan.

Valid values are between 0,0 and 1.0, inclusive.

```bash
$ binwalk -H --trigger=0.8 firmware.bin
```
***

<a name="block">
### -K, --block=&lt;int&gt;

Sets the block size, in bytes, used during analysis.

When used with <a href="#entropy">--entropy</a> or <a href="#heuristic">--heuristic</a>, this determines the size of each block analyzed during entropy analysis.

When used with <a href="#hexdump">--hexdump</a>, this sets the number of bytes displayed per line in the hex output.

```bash
$ binwalk --diff -K 8 firmware1.bin firmware2.bin
```
***

<a name="nplot">
### -N, --nplot

Disables graphical entropy plots for the <a href="#entropy">--entropy</a> and <a href="#heuristic">--heuristic</a> scans.

```bash
$ binwalk --entropy -N firmware.bin
```
***

<a name="nlegend">
### -Q, --nlegend

Omits the legend from the entropy plot(s) generated by <a href="#entropy">--entropy</a> and <a href="#heuristic">--heuristic</a>:

```bash
$ binwalk --entropy -Q firmware.bin
```
***

<a name="save">
### -J, --save

Automatically saves the entropy plot generated by <a href="#entropy">--entropy</a> and <a href="#heuristic">--heuristic</a> to an SVG file instead of displaying it.

This option is implied if multiple files are specified when running <a href="#entropy">--entropy</a> or <a href="#heuristic">--heuristic</a>:

```bash
$ binwalk --entropy -J firmware.bin
```
***

<a name="hexdump">
### -W, --hexdump

Performs a hex dump of the input file(s) and color-codes bytes as follows:

<ul>
	<li><a href="#green">Green</a> - These bytes were the same in all files</li>
	<li><a href="#red">Red</a>   - These bytes were different in all files</li>
	<li><a href="#blue">Blue</a>  - These bytes were only different in some files</li>
</ul>

Any arbitrary number of files may be diffed; additional useful options are <a href="#block">--block</a>, <a href="#offset">--offset</a>, <a href="#length">--length</a> and <a href="#terse">--terse</a>:

```bash
$ binwalk -W --block=8 --length=64 firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="green">
### -G, --green

Only display lines that contain green bytes during a <a href="#hexdump">--hexdump</a>:

```bash
$ binwalk -W --green firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="red">
### -i, --red

Only display lines that contain red bytes during a <a href="#hexdump">--hexdump</a>:

```bash
$ binwalk -W --red firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="blue">
### -U, --blue

Only display lines that contain blue bytes during a <a href="#hexdump">--hexdump</a>:

```bash
$ binwalk -W --blue firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="terse">
### -w, --terse

When performing a <a href="#hexdump">--hexdump</a>, only display a hex dump of the first file.

Useful when diffing many files that don't all fit on the screen:

```bash
$ binwalk -W --terse firmware1.bin firmware2.bin firmware3.bin
```
***

<a name="3D">
### -3, --3D

Generates a 3D visualization of a file or files by treating every 3 characters as an x-y-z coordinate in a three dimensional plane.

Useful for identifying data patterns of various file and data types:

```bash
$ binwalk --3D firmware.bin
```
***

<a name="2D">
### -2, --2D

The same as <a href="#3D">--3D</a>, except data points are only plotted on the faces of the three dimensional plane.

```bash
$ binwalk --2D firmware.bin
```
***

<a name="points">
### -Z, --points=&lt;int&gt;

Manually sets the maximum number of data points displayed in the <a href="#3D">--3D</a> or <a href="#2D">--2D</a> plots (by default this is auto-calculated).

Useful when the auto-calculated number of points is too great or too little for creating recognizable patterns:

```bash
$ binwalk -3 --points=15000 firmware.bin
```
***

<a name="grids">
### -V, --grids

Display grid lines for the three dimensional axis when generating <a href="#3D">--3D</a> or <a href="#2D">--2D</a> plots:

```bash
$ binwalk -3 --grids firmware.bin
```
***

<a name="dd">
### -D, --dd=&lt;type:ext[:cmd]&gt;

Extracts files identified during a <a href="#binwalk">--binwalk</a> scan. Multiple --dd options may be specified.

<ul>
	<li><strong>type</strong> is a lower case string found in the signature description (regular expressions are supported)</li>
	<li><strong>ext</strong> is the file extension to use when saving the data disk</li>
	<li><strong>cmd</strong> is an optional command to execute after the data has been saved to disk</li>
</ul>

By default, the file name is the hexadecimal offset where the signature was found, unless an alternate file name is specified in the signature itself.

The following example demonstrates specifying an extraction rule using the --dd option that will extract any signature that contains the string 'zip archive' with a file extension of 'zip', and subsequently execute the 'unzip' command.

Note the use of the '%e' placeholder. This placeholder will be replaced with the relative path to the extracted file when the unzip command is executed:

```bash
$ binwalk -D 'zip archive:zip:unzip %e' firmware.bin
```
***

<a name="extract">
### -e, --extract

Loads common <a href="#dd">--dd</a> extraction rules from a predefined file.

```bash
$ binwalk -e firmware.bin
```
***

<a name="matryoshka">
### -M, --matryoshka

This option will recursively scan extracted files during a <a href="#binwalk">--binwalk</a> scan. Only valid when used with <a href="#extract">--extract</a> or <a href="#dd">--dd</a>.

```bash
$ binwalk -e -M firmware.bin
```
***

<a name="depth">
### -d, --depth=&lt;int&gt;

Limit the <a href="#matryoshka">--matryoshka</a> recursion depth. By default, the depth is set to 8.

Only applicable when used with the <a href="#matryoshka">--matryoshka</a> option:

```bash
$ binwalk -Me -d 5 firmware.bin
```
***

<a name="size">
### -j, --size=&lt;int&gt;

Limit the size of data carved out of the target file(s). By default, there is no size limit.

Only valid when used with <a href="#extract">--extract</a> or <a href="#dd">--dd</a>.

Note that this option does not limit the size of data extracted / decompressed by external extraction utilities.

Useful when carving or extracting data from large files with limited disk space:

```bash
$ binwalk -e --size=0x100000 firmware.bin
```
***

<a name="rm">
### -r, --rm

Cleans up zero-size files and files that couldn't be processed by extraction utilities during extraction.

Only valid when used with <a href="#extract">--extract</a> or <a href="#dd">--dd</a>.

Useful for cleaning up false-positive files copied out of the target file(s) during extraction:

```bash
$ binwalk -e -r firmware.bin
```
***

<a name="carve">
### -z, --carve

Performs data carving only, does not execute external extraction utilities.

Only valid when used with <a href="#extract">--extract</a> or <a href="#dd">--dd</a>. Implies <a href="#honor-footers">--honor-footers</a>.

Useful for when you want to simply carve data from the target file(s), but not automatically extract / decompress that data:

```bash
$ binwalk -e --carve firmware.bin
```
***

<a name="fuzzy">
### -F, --fuzzy

Compares files and directory contents using fuzzy hash matching.

An arbitrary number of files/directories may be specified, with the following rules:

<ul>
	<li>If only files are specified, the first file will be compared against all other specified files</li>
	<li>If only directories are specified, the files in the first directory will be compared against the files in all other specified directories</li>
	<li>If a file and directories are specified, the files in the specified directories will be compared against the specified file (the file must come first on the command line)</li>
</ul>

Note that file-specific general options such as <a href="#length">--length</a>, <a href="#offset">--offset</a> and <a href="#swap">--swap</a> are not applicable when used with this scan.

```bash
$ binwalk --fuzzy squashfs-root-1/ squashfs-root-2/
```
***

<a name="cutoff">
### -u, --cutoff=&lt;int&gt;

Set the cutoff percentage which determines if two files are a match or not.

Only useful when used with <a href="#diff">--diff</a> or <a href="#same">--same</a>.

For example, to show all files that are 40% similar or better:

```bash
$ binwalk -F -s --cutoff=40 squashfs-root-1/ squashfs-root-2/
```
***

<a name="strings">
### -S, --strings

Only compare the strings inside of files, rather than the entire file contents.

Only applicable when used with <a href="#fuzzy">--fuzzy</a>.

```bash
$ binwalk -F --strings squashfs-root-1/ squashfs-root-2/
```
***

<a name="same">
### -s, --same

Only show files that are the same.

Only applicable when used with <a href="#fuzzy">--fuzzy</a>.

```bash
$ binwalk -F --same squashfs-root-1/ squashfs-root-2/
```
***

<a name="diff">
### -p, --diff

Only show files that are the different.

Only applicable when used with <a href="#fuzzy">--fuzzy</a>.

```bash
$ binwalk -F --diff squashfs-root-1/ squashfs-root-2/
```
***

<a name="name">
### -n, --name

Only compare files whose base names are the same.

Only applicable when used with <a href="#fuzzy">--fuzzy</a>.

```bash
$ binwalk -F --name squashfs-root-1/ squashfs-root-2/
```
***

<a name="symlinks">
### -L, --symlinks

Don't ignore symlinks (ignored by default).

Only applicable when used with <a href="#fuzzy">--fuzzy</a>.

```bash
$ binwalk -F --symlinks squashfs-root-1/ squashfs-root-2/
```
***

<a name="deflate">
### -X, --deflate

Identifies probable raw deflate compressed data streams by brute-force.

Useful for recovering data from files with corrupt/modified/missing headers (gzip, zlib, etc).

This scan can be slow, so it is useful to limit the scanned area with <a href="#offset">--offset</a> and/or <a href="#length">--length</a>:

```bash
$ binwalk --deflate -o 0x100 -l 10000 firmware.bin
```
***

<a name="offset">
### -o, --offset=&lt;int&gt;

Sets the starting offset at which to begin analyzing a target file. A negative offset (distance from End-Of-File) may also be specified:

```bash
$ binwalk --offset=0x100 firmware.bin
```
***

<a name="length">
### -l, --length=&lt;int&gt;

Sets the number of bytes to analyze in a target file:

```bash
$ binwalk --length=0x100 firmware.bin
```
***

<a name="log">
### -f, --log=&lt;file&gt;

Log scan results to the specified file.

Data saved to the log file will be identical to that displayed in the terminal unless <a href="#csv">--csv</a> is specified.

Data will be saved to the log file even if <a href="#quiet">--quiet</a> is specified:

```bash
$ binwalk --log=binwalk.log firmware.bin
```
***

<a name="csv">
### -c, --csv

Causes log data to be saved in CSV format. This option is ignored if used with <a href="#cast">--cast</a> or <a href="#hexdump">--hexdump</a>.

Only valid when combined with the <a href="#file">--file</a> option:

```bash
$ binwalk -f binwalk.log --csv firmware.bin
```
***

<a name="term">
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

<a name="quiet">
### -q, --quiet

Disables output to stdout.

Most convenient when used with <a href="#file">--file</a> or verbose scans like <a href="#entropy">--entropy</a> / <a href="#heuristic">--heuristic</a>:

```bash
$ binwalk --quiet -f binwalk.log firmware.bin
```
***

<a name="verbose">
### -v, --verbose

Enables verbose output, including target file MD5 and scan timestamp.

If specified twice, output from external extraction utilities will be displayed if <a href="#extract">--extract</a> has also been specified:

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
