Although accuracy is paramount, a conscious effort has been made to keep binwalk's signature scans fast and efficient, even when run against very large files.

Using binwalk v2.1.0 in a 32 bit Ubuntu 14.04 virtual machine using a single-core 2.5GHz Intel i5 processor, 100MB of `/dev/urandom` data was scanned for 304 different signatures in just under 36 seconds; **this is the equivalent of over 880,000,000 signature scans per second**, or approximately one scan every 2.8 CPU clock cycles.

This, coupled with smart signature parsing, allows binwalk to scan in seconds what takes other tools minutes or even hours.