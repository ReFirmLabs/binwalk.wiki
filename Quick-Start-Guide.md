### Installation

Download binwalk:

```bash
$ wget https://github.com/ReFirmLabs/binwalk/archive/master.zip
$ unzip master.zip
```

Install binwalk; if you have a previously installed version of binwalk, it is suggested that you uninstall it before upgrading:

```bash
$ (cd binwalk-master && sudo python setup.py uninstall && sudo python setup.py install)
```

Debian users can install all optional and suggested extractors/dependencies using the included `deps.sh` script (recommended):

```bash
$ sudo ./binwalk-master/deps.sh
```

If you are not a Debian user, or if you wish to install only selected dependencies, see the [INSTALL](https://github.com/ReFirmLabs/binwalk/blob/master/INSTALL.md) documentation for more details.

### Scanning Firmware

The primary - and by far the most popular - feature of binwalk is its signature scanning. 

Binwalk can scan a firmware image for many different embedded file types and file systems; just give it a list of files to scan:

```bash
$ binwalk firmware.bin

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
0         	0x0       	DLOB firmware header, boot partition: "dev=/dev/mtdblock/2"
112       	0x70      	LZMA compressed data, properties: 0x5D, dictionary size: 33554432 bytes, uncompressed size: 3797616 bytes
1310832   	0x140070  	PackImg section delimiter tag, little endian size: 13644032 bytes; big endian size: 3264512 bytes
1310864   	0x140090  	Squashfs filesystem, little endian, version 4.0, compression:lzma, size: 3264162 bytes,  1866 inodes, blocksize: 65536 bytes, created: Tue Apr  3 04:12:22 2012

```

### File Extraction

You can tell binwalk to extract any files that it finds in the firmware image with the `-e` option:

```bash
$ binwalk -e firmware.bin
```

Binwalk will even recursively scan files as it extracts them if you also specify the `-M` option:

```bash
$ binwalk -Me firmware.bin
```

And if the `-r` option is specified, any file signatures that couldn't be extracted - or that resulted in 0-size files - will be automatically deleted:

```bash
$ binwalk -Mre firmware.bin
```

To extract one specific signature type, specify one or more [[-D type|Usage#-d---ddtypeextcmd]] options:

```bash
$ binwalk -D 'png image:png' firmware.bin
```

### Entropy Analysis

What happens if binwalk doesn't report any signatures? Or, how do you know binwalk didn't miss anything interesting?

Entropy analysis can help identify interesting sections of data inside a firmware image:

```bash
$ binwalk -E firmware.bin
```

![Entropy analysis](https://user-images.githubusercontent.com/34044521/61085404-2cca8000-a3fe-11e9-9555-98b258c9e249.png?s=100)

**HINT:** You can combine other scans with the entropy scan. For example, you can combine a signature scan with an entropy scan:

```bash
$ binwalk -B -E firmware.bin

DECIMAL   	HEX       	DESCRIPTION
-------------------------------------------------------------------------------------------------------------------
36625     	0x8F11    	Zlib header, default compression

```

![Combined scan](http://binwalk.org/wp-content/uploads/2013/11/entropy_signature.png)