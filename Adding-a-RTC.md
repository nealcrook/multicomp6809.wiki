The easiest way to add a real-time clock (RTC) is to get a pre-built DS1302 module from EBAY. If you use the hook-up described below, the clock code in my NitrOS9 port will work without modification.

````
       -- 3 GPIO mapped to "group A" connector. Pin 1..3 of that connector
        -- assigned to bit 0..2 of gpio0.
        -- Intended for connection to DS1302 RTC as follows:
        -- bit 2: CE          (FPGA PIN 42)
        -- bit 1: SCLK        (FPGA PIN 41)
        -- bit 0: I/O (Data)  (FPGA PIN 40)
````