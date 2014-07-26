Although accuracy is paramount, a conscious effort has been made to keep binwalk's signature scans fast and efficient, even when run against very large files.

The following signature scan speed tests were conducted against binwalk v1.2 running in an Ubuntu 12.04 virtual machine using a single-core 2.5GHz Intel i5 processor.

The scans were run against several different 100MB files. The contents of each file were uniquely generated from /dev/urandom data.

On the above described hardware, binwalk scanned every offset in each 100MB file for 196 different signatures in just over 25 seconds; **this is the equivalent of over 800,000,000 signature scans per second**, or approximately one scan every 3 CPU clock cycles.

This, coupled with smart signature parsing, allows binwalk to scan in seconds what takes other tools minutes or even hours.