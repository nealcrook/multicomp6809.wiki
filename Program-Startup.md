The FORTH code for reading and writing the SDcard and for loading and starting all of the other environments (from images stored on SDcard) is shown below. This also acts as an example of the output of the forth_block2ascii script.

````
          +----------------------------------------------------------------+
  051:00  |\ Multicomp extras: SDCARD access                     29aug15nac|  116A
  051:01  |HEX                                                             |  0885
  051:02  |: SDLBA2  ( n -- ) FFDC C! ;                                    |  0A3D
  051:03  |: SDLBA10 ( n -- ) DUP FF AND FFDA C! 8 RSHIFT FFDB C! ;        |  0D70
  051:04  |                                                                |  0800
  051:05  |: SDIDLE FFD9 BEGIN DUP C@ 80 = UNTIL DROP ;                    |  0D2A
  051:06  |                                                                |  0800
  051:07  |: SDRD ( block c-addr-dest -- ) \ read 512 bytes                |  101C
  051:08  |  SWAP SDLBA10 SDIDLE 0 FFD9 C! ( read)  DUP 200 + SWAP DO      |  0E55
  051:09  |    FFD9 BEGIN DUP C@ E0 = UNTIL DROP ( byte available)         |  0FD3
  051:10  |    FFD8 C@ I C! LOOP ;                                         |  09ED
  051:11  |                                                                |  0800
  051:12  |: SDWR ( block c-addr-src -- ) \ write 512 bytes                |  1056
  051:13  |  SWAP SDLBA10 SDIDLE 1 FFD9 C! ( write) DUP 200 + SWAP DO      |  0EC5
  051:14  |    FFD9 BEGIN DUP C@ A0 = UNTIL DROP ( space available)        |  1007
  051:15  |    I C@ FFD8 C! LOOP ;                                         |  09ED
          +----------------------------------------------------------------+  C806
````

````
          +----------------------------------------------------------------+
  052:00  |\ Multicomp extras: SDCARD access                     29aug15nac|  116A
  052:01  |: SDRDn ( block c-addr-dest #blocks --)                         |  0F14
  052:02  |  0 DO 2DUP SDRD 200 + SWAP 1+ SWAP                             |  0B7A
  052:03  |    LOOP 2DROP ;                                                |  099C
  052:04  |                                                                |  0800
  052:05  |: SDRD256 ( block c-addr-dest -- ) \ first 256bytes of block    |  12CA
  052:06  |  SWAP SDLBA10 SDIDLE 0 FFD9 C! ( read)  DUP 100 + SWAP DO      |  0E54
  052:07  |    FFD9 BEGIN DUP C@ E0 = UNTIL DROP ( byte available)         |  0FD3
  052:08  |    FFD8 C@ I C! LOOP                                           |  09D2
  052:09  |  100 0 DO ( 256 bytes)                                         |  0A69
  052:10  |    FFD9 BEGIN DUP C@ E0 = UNTIL DROP ( byte available)         |  0FD3
  052:11  |    FFD8 C@ DROP LOOP ;                                         |  0A55
  052:12  |                                                                |  0800
  052:13  |: SDRD256n ( block c-addr-dest #blocks --)                      |  0F51
  052:14  |  0 DO 2DUP SDRD256 100 + SWAP 1+ SWAP                          |  0BB6
  052:15  |    LOOP 2DROP ;                                                |  099C
          +----------------------------------------------------------------+  C98B
````

````
          +----------------------------------------------------------------+
  053:00  |\ Multicomp extras: SDCARD access                     17jan16nac|  1164
  053:01  |: SDWRn ( block c-addr-dest #blocks --)                         |  0F27
  053:02  |  0 DO 2DUP SDWR 200 + SWAP 1+ SWAP                             |  0B8D
  053:03  |    LOOP 2DROP ;                                                |  099C
  053:04  |                                                                |  0800
  053:05  |: SDWRZ ( block -- ) \ write 512 bytes of 0                     |  0ED5
  053:06  |  SDLBA10 SDIDLE 1 FFD9 C! ( write) 200 0 DO                    |  0CCB
  053:07  |    FFD9 BEGIN DUP C@ A0 = UNTIL DROP ( space available)        |  1007
  053:08  |    0 FFD8 C! LOOP ;                                            |  0991
  053:09  |                                                                |  0800
  053:10  |                                                                |  0800
  053:11  |                                                                |  0800
  053:12  |                                                                |  0800
  053:13  |                                                                |  0800
  053:14  |                                                                |  0800
  053:15  |                                                                |  0800
          +----------------------------------------------------------------+  AAEC
````

````
          +----------------------------------------------------------------+
  054:00  |\ Multicomp extras: helpers for bootloaders           22jun15nac|  1508
  054:01  |: piv ( --) \ helper for PIVOT, PIVOTRST                        |  0EA0
  054:02  |  4F   1000 C!                     ( CLRA)                      |  0952
  054:03  |  1F8B 1001 !                      ( TFR A,DP)                  |  09D2
  054:04  |  86A0 1003 !                      ( LDA #A0)                   |  095A
  054:05  |  B7   1005 C! FFDE 1006 !         ( STA FFDE ; page ROM out)   |  0D6C
  054:06  |  1000 EXECUTE                                                  |  0974
  054:07  |;                                                               |  081B
  054:08  |                                                                |  0800
  054:09  |: PIVOT ( addr --) \ copy to RAM, init DP, disable ROM, jump    |  1256
  054:10  |  7E   1008 C!      1009 !         ( JMP addr ; go there)       |  0CD0
  054:11  |  piv ;                                                         |  090A
  054:12  |                                                                |  0800
  054:13  |: PIVOTRST ( - ) \ copy to RAM, init DP, disable ROM, jump rst  |  12C0
  054:14  |  6E9F 1008  ! FFFE 100A !         ( JMP [FFFE] ; go there)     |  0D7E
  054:15  |  piv ;                                                         |  090A
          +----------------------------------------------------------------+  C099
````

````
          +----------------------------------------------------------------+
  055:00  |: MMUMAP \ enable MMU with 1-1 mapping                29aug15nac|  1110
  055:01  |  10 0 DO I DUP 8 LSHIFT OR FFDE ! LOOP 20 FFDE C! ;            |  0CFF
  055:02  |                                                                |  0800
  055:03  |: EFTOCD ( --) \ map top 8K to C000-DFFF so it can be loaded    |  1164
  055:04  |  2607 FFDE ! ;                                                 |  0900
  055:05  |                                                                |  0800
  055:06  |: CDTOCD ( --) \ restore 1-1 map                                |  0CA3
  055:07  |  2606 FFDE ! ;                                                 |  08FF
  055:08  |                                                                |  0800
  055:09  |                                                                |  0800
  055:10  |                                                                |  0800
  055:11  |                                                                |  0800
  055:12  |                                                                |  0800
  055:13  |                                                                |  0800
  055:14  |                                                                |  0800
  055:15  |                                                                |  0800
          +----------------------------------------------------------------+  9E15
````

````
          +----------------------------------------------------------------+
  056:00  |\ Multicomp extras: start CUBIX/BASIC/BUGGY/FORTH     29aug15nac|  13E0
  056:01  |: CUBIX \ 4KB from SD at 0x2.0000                               |  0C7A
  056:02  |  MMUMAP EFTOCD                                                 |  0A02
  056:03  |  2 SDLBA2 0 D800 4 SDRDn 0 SDLBA2 \ load bootloader to F800    |  1095
  056:04  |  CDTOCD PIVOTRST ;                \ restore map, go thru RST   |  1053
  056:05  |                                                                |  0800
  056:06  |: SDBOOT ( n - ) \ 8KB from SD at 0x2.nnnn and jmp thru RST     |  11A8
  056:07  |  MMUMAP EFTOCD 2 SDLBA2                                        |  0AEC
  056:08  |  ( n ) C000 10 SDRDn 0 SDLBA2  \ load 8Kb from n to E000       |  0F11
  056:09  |  CDTOCD 2787 FFDE ! PIVOTRST ; \ restore map, protect, jmp     |  11E3
  056:10  |: BASIC   1000 SDBOOT ; \ on SD at 0x2.1000                     |  0CD1
  056:11  |: SDFORTH 0FF0 SDBOOT ; \ on SD at 0x2.0FF0 - blk file with src |  11C9
  056:12  |: BUGGY \ 7KB from SD at 0x2.1E00                               |  0C96
  056:13  |  MMUMAP EFTOCD                                                 |  0A02
  056:14  |  2 SDLBA2 1E00 C400 E SDRDn 0 SDLBA2 \ load to E400            |  0DF7
  056:15  |  CDTOCD PIVOTRST ; \ restore map, go thru RST vector           |  1226
          +----------------------------------------------------------------+  E61B
````

````
          +----------------------------------------------------------------+
  057:00  |\ Multicomp extras: start FLEX or NITROS9             30aug15nac|  12D5
  057:01  |: FLEX \ 512 bytes (256 used) from SD at 0x2.2000               |  0F2D
  057:02  |  MMUMAP                                                        |  090D
  057:03  |  2 SDLBA2 2000 C100 SDRD 0 SDLBA2                              |  0B15
  057:04  |  C100 PIVOT ;                  ( entry point of loader)        |  0EDA
  057:05  |                                                                |  0800
  057:06  |: NITROS9 \ load track34 and start it                           |  0F48
  057:07  |  \ disk is on SD at 0x2.8000 so track34 is at 0x2.84C8         |  10BA
  057:08  |  MMUMAP EFTOCD                                                 |  0A02
  057:09  |  2 SDLBA2 84C8 2600   \ load from 0x2.84C8 to 2600             |  0E03
  057:10  |  12 SDRD256n 0 SDLBA2 \ 18 (hex 12) 256-byte sectors           |  0F62
  057:11  |  \ vectors to RAM expected by krn                              |  0F5D
  057:12  |  0100 DFF2 ! 0103 DFF4 ! 010F DFF6 ! \ SWI3 SWI2 FIRQ          |  0CA4
  057:13  |  010C DFF8 ! 0106 DFFA ! 0109 DFFC ! \ IRQ  SWI  NMI           |  0C73
  057:14  |  CDTOCD 2602 PIVOT ;  \ restore map, start at 2602             |  0FFF
  057:15  |                                                                |  0800
          +----------------------------------------------------------------+  D4DA
````



## Starting BASIC

## Starting BUGGY

## Starting CUBIX

## Starting FLEX

## Starting NitrOS-9 Level 1

## Starting NitrOS-9 Level 2

## Starting Fuzix