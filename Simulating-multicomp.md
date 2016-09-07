The Quartus tool-chain has a built-in (though somewhat restricted) copy of the Mentor Modelsim simulation tool. Using this, you can verify and/or debug multicomp design changes. This can be far quicker and more insightful that programming an FPGA and trying it out.

This set of pages describes how to get started, how to write test programs and how to go about debugging using waveforms and code breakpoints.

# Prerequisites

The descriptions here assume a certain amount of background knowledge in the reader. In particular, you should:

* Have Quartus installed and running
* Have the multicompPCB project set up
* Know how to rebuild the project and reprogram the FPGA with the generated image
* Know how to write simple 6809 assembler programs
* Have a 6809 tool-chain set up allowing you to assemble and link aforementioned programs
* Be familiar with the multicompPCB hierarchy (eg, the different blocks and vaguely how they connect together)
* Be comfortable looking at waveforms and schematics
* Be familiar with digital design (at least, the distinction between combinational logic like a decoder and sequential logic like a counter or state machine). You need not be a VHDL expert.

If you want to simulate a multicomp design using a processor other than the 6809 I suggest that you follow the steps here with the 6809 design. It should then be clear how to apply your learning to some other processor or design variant.

All of my work has been done using the Linux version of Quartus. It should all work with Windows also (I welcome any feedback on windows-related differences).

**These notes have not yet been beta-tested by anyone so there may be errors. If you try to follow them and encounter errors, please let me know and I will try to help you and document the changes. Likewise, if you try to follow them and it all works out as described, I'd like to know that, too.**

# Background/Overview

# Setup

# First simulation

## Compilation

## Recompiling after a design change

## Elaboration

## Simulation

# Writing a test program

# Inspecting the design using the waveform viewer

# Source-code debugging
