1. What are the PCI bus addresses?
00:03.0
00:08.0

2. Do they have the same vendor id and/or device id?
Yes.
Vendor: Intel Corporation
Device: 82540EM Gigabit Ethernet Controller

3. What kernel driver is managing each controller?
00:03.0: e1000
00:08.0: e1000
they use the same driver.

4. What are the tarting addresses and sizes of the memory-mapped & I/O-port resources assigned to your experimental ethernet controller?

5. Which interrupt line is associated with your experimental Ethernet controller?
00:03.0: Interrupt: pin A routed to IRQ 19
00:08.0: Interrupt: pin A routed to IRQ 16
