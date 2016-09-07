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
* 

All of htes