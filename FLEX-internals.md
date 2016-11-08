Apart from the source code itself, the best guide to FLEX internals is the TSC manual "FLEX Programmers Manual" (FPM) -- sometimes referred to as the Advanced Programmers Guide? (APG) which is now freely available in electronic form.

Multiple versions of 6800 and 6809 FLEX were released, and I have not seen any release notes or other commentary that enumerates the versions or the changes between versions. However, a little archaeology can uncover some facts.

## FLEX Disk Format

See chapter V of the FPM. See also the TSC "6809 FLEX Adaption Guide".

## FLEX File Format

See chapter V of the FPM. See also the TSC "6809 FLEX Diagnostics" manual (for details of the format of random access files).

## FLEX Memory Map

The overall system memory map is shown below. This is a combination of material from the FPM (p57) and material from the FLEX source.

````
ADDRESS       MODULE    DESCRIPTION
0000 - BFFF             User RAM (Some of the lower end of this area is used by certain utilities such as NEWDISK.)
C000 - C07F             Stack Area (SP is initialized to C07F)
C080 - C0FF             Input Buffer
C100 - C6FF             Utility Command Area
C700 - C83F   SPOOL     Scheduler & Printer Spooler
C840 - C97F   FLEX      System FCB
C980 - CBFF   FLEX      System Files Area
CC00 - D36F   FLEX      DOS
D370 - D3FF   TERMIO    Platform-specific terminal I/O
D400 - DDFF   FLEXFMS   FMS
DE00 - DFFF   DISK      Platform-specific disk drivers
````

The core executable of FLEX is loaded from the file FLEX.SYS, which is platform-specific. This in turn is created by appending platform-specific modules to the platform-independent FLEX.COR (refer to the Adaption Guide). Basically, FLEX.COR is the concatenation of SPOOL, FLEX and FLEXFMS. FLEX.SYS is created by appending TERMIO and DISK to FLEX.COR -- since TERMIO and DISK are platform-specific, their names might vary.

I'm using the word "modules" to refer to these lumps of code, but they are simply FLEX bin files. The append process just puts them together into a single file; there is no linking or other resolution process involved. Any communication between the different modules is through "known" entry points.

Each FLEX bin file is in a record format. Its final sector is padded with null records. When the files are appended, that is done on a sector boundary, with the result that the null records remain between what were separate modules. Because of this, it is possible to take a FLEX.SYS or FLEX.COR and break it into its component parts.


The FLEX bin format


FLEX source code released by TSC shows that the 

