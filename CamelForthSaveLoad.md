This discusses various CamelForth internals and works up to a description of the a set of words that can be used to save and load compiled code. This description assumes that you have worked through a FORTH tutorial and have a vague idea what's going on!

== CamelForth memory map ==

When you write new definitions in CamelForth they are stored in a data-structure called the Dictionary. All the "baked in" definitions are in ROM and new definitions that you write are stored in RAM, starting at address 0. The dictionary in RAM contains header information, code and read/write data. The dictionary in ROM necessarily does not contain read/write data; instead it contains references to locations in RAM.

In order to run correctly on even the smallest Multicomp09 system, CamelForth is built to use 2KBytes of RAM, in the region 0x0000 - 0x07FF. The dictionary grows up from 0. At the top of memory is a small region for data storage (variables declared in the ROM dictionary), a region reserved for the structure stack and a region reserved for the return stack. Below that is the data stack pointer; the data stack (aka "the parameter stack" or simply "the stack") grows downwards from that point. If  the Dictionary or the Stack grow too big, they will meet and corrupt one another (there is no protection or detection of this condition).

Most Multicomp09 systems (once debugged) have loads of memory. There's a very simple trick to avoid the memory restriction just described. Simply go:

{code}
HEX 1000 ALLOT
{code}

