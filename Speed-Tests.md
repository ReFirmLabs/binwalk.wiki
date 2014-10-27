Although accuracy is paramount, a conscious effort has been made to keep binwalk's signature scans fast and efficient, even when run against very large files.

Using binwalk v2.1.0 in a 32 bit Ubuntu 14.04 virtual machine with a single-core 2.5GHz Intel i5 processor, multiple 100MB files full of `/dev/urandom` data were scanned for 304 different signatures in an average of 33.5 seconds per file; **this is the equivalent of over 950,000,000 signature scans per second**, or approximately one scan every 2.6 CPU clock cycles.

This, coupled with smart signature parsing, allows binwalk to scan in seconds what takes other tools minutes or even hours.