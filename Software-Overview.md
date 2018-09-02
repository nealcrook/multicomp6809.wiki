## Memory Map

The memory map is straightforward (and is backwards-compatible with Grant's original design):

* I/O occupies 16 bytes from $FFD0-FFDF. I/O decode has the highest priority so that any ROM or RAM decoded at the same address is hidden.
* The ROM occupies 8Kbytes from $E000-$FFFF, which includes the address range $FFE0-$FFFF occupied by the CPU's exception vectors. The ROM is enabled at reset but can be disabled (and re-enabled) under software control. When the ROM is enabled its decode has the second highest priority so that any RAM decoded at the same address is hidden.
* The RAM is decoded from $0000 upwards ($0000-$07FFF for the 2Kbyte of internal RAM, if configured).

More details can be found in the [[Programming Guide]]

## SDcard

TODO

## Running other software

TODO