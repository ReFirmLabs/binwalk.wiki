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