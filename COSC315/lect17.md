# test stuff
- memroy stuff heavy 
- semaphores and locks 
- calculations 
- page translation 
- dining philosphiors 
- what makes a deadlock possible 

- need to know LRU and FIFO


# IO and disk

deivce registars: status :: command :: data

are interupts worse than polling?

they can be.


- Fast device -> better to spin than take interupt overhaed
    - device time unknown?
    - hybrid approach (spin then use interupts) 
- flood of interupts arrive 
  - can lead to livelock (always handling intuerpts)
  - better to ignore interupts while make some progrss handling them
- other imporvments
  - interupt coalescing (btch together several interupts) 

- protocol varaints 
  - status checks polling vs interupts
  - data: POI vs DMA
  - control: special instructions

- POI (progrmaed I/O)
  - cpu directly tells device what the data is
- DMA (direct Memory Acess)
  - Cpu leaves data in memory
  - Device reads data directly from memory 
- special instructions:
  - each has a port 
  - in/out instructions (x86) communicate with device
- memory-mapped I/O
  - H/W maps registars into address space
  - loads/stores sent to device
- dosn't matter much (both are used)

- problem 
  - many many devices
  - each has its own protocol
- how can we avoid writing a slightly OS for each H/W combination?
- wirte device driver for each device
- drivers are 70% of linux source code
- HAL (Hardware abstraction layer)

- disk has a sector-addressable adress space 
  - appears as an array of sectors (block level device)
  - sector is read/writeen as a unit
- sectors are typically 512 bytes or 4096 bytes
- main operations
  - reads + writes to sectors
- mechanical (slow) natures makes managment intersting
- read/write head (magnetic) must be positioned in correct area as sector passes underneath. 

- reading /writing
- three components:
  - time = seek + rotation + tranfer time
- seek cost:
- function of cylinder distance 
  - not purely linear cost
- must accelerate, coast decelrate, settle
- settling lone can take .5 to 2ms
- entire seeks often takes several milliseconds
  - 4-10ms
- approximate average seek distance = 1/3 max seek distnace. 
- roationsal cost:
  -  depends on rotations per minute (RPM)
     -  7200 rpm is common 15000 rpm is high end
  - with 7200 rpm how long to rotate around?
    - 1/7200 rpm
    - 1 min./7200 roataions = 
    - 1 sec/ 7200 rotations
    - 8.3ms/ rotation
- transfer cost:
  - pretty fast -> depedns on rpm (surface speed) and sector density
  - 100+ MB/s is typical for maximuim transfer rate
  - how long to tranfer 512 bytes at 100MB per seconds
  - 512byte * (1s/100MB) = 5us

- sequentail access are good 
- non sequientail not good


