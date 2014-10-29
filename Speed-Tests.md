Although accuracy is paramount, a conscious effort has been made to keep binwalk's signature scans fast and efficient, even when run against very large files.

Using binwalk v2.1.0 in a 32 bit Ubuntu 14.04 virtual machine with a single-core 2.5GHz Intel i5 processor, ten 100MB files full of `/dev/urandom` data were scanned for 313 different signatures in 319 seconds; **this is the equivalent of over 1,000,000,000 signature scans per second**, or approximately one scan every 2.5 CPU clock cycles.

This, coupled with smart signature parsing, allows binwalk to scan in seconds what takes other tools minutes or even hours.