
# lec 11
lab 5 focus on semaphores 

# memory 

challenges with memory virtaulization 
- in the system 
  - multiple processes ran at the same time 
- each bellieves:
   - own all memory 
   - starts at adress 0 
    - no one else can see its data
  - none of that is actually true
-  challeneges 
   -  how does the os give each process a private address space?
   -  how do we prevent processes from corrupting each other ?
   -  what hardware support is required?
   -  what are the limits of methods? 
- key idea:
  - the cpu virtualizes time. memory virtualizes space.

- key points
  - what is the address space of a process (review)
  - what are the diffrent ways that os ...
### Memory Virtualization

- what is memory virt.
  - os virts. its physical memory 
  - os provides an illusion memory space per each process 
  - it seems to be seen like each process uses the whole memory. 
- program executable starts out on disk
  - the os loads the program into memory
  - the cpu fetches instruction and data from memory while executing the program 
- terminology
  - physical adress
    - a real adress in meemory 
  - virtual adress
    - an adress relitive to the start of a processes address space 
  - segment 
    - a chunk of memry assigned to a process


virtualization of memeroy hlep protect hardware acess for secruity like privlege access, currpting data from one process to another, etc.

## uniProgramming 
 - os gets a fixed part of memory (highest memor in DOS) 0 is highest. 
 - one process executes at a time 
 - process is alawys loaded starting at address 0.
 - process executes in a contiguous of memory
 - compiler can generate physical addresses.
 - maximum address = memory size - os size
 - os is protected from process by checking addresses used by process. 

## mulitprogramming goals (with ememroy)
- transparency
  - processes are not aware that memeory is shared
  - works regardless of number and/or location of processes
- protection
  - cannot currupt os or other processes
- privacy
  - cannot read data of other processes
- efficiency
  - do not waste memory reources (minimize fragmentation)
- sharing
  - cooperating processes can share portions of address space. 

## abstraction: address space

- address space
  - each process has set of addreses that map of bytes
- problem
  - how can os provide illusion of private address space to each process?
  - address sapce has static and dynamic components
- static
  - code and some global vars
- dynamic
  - stack and heap


is there is no static data location for globals then the global vars goes into the smae place code is. 

## heap vs stack
- stack
  - memeory is freed in opposite order fro mallocation
  - simple and effiecnet implementation:
    - pointer separates allocated and freed space
  - allocate -> increment pointer (push)
  - free -> drecrment pointer (pop)
  - no fragmentation
  - os uses stack. for procedure call frames
    - local varaibles and parameters 
- Heap 
  - allocates from any random location (malloc())
  - heap memory consits of allocated areas and free areas (holes)
  - order of allocation and free is unpredicitble 
  - advantage
    - works for all data structures 
  - disadvantages
    - allocation can be slow 
  - end up with small chunks of free space -> fragmentation
    - where to allocate 12 bytes? 16 bytes? 24 bytes?
  - what is os's role in mamanging heap?
    - os give big chunk of free memroy to process library manages individual allocations. 
  - it essential tracks free locations and then when alloacting looks for the first free spot were the data will fit. 

## how to virtualize memory 
- problem
  -  how to run multiple processes simultaneously?
  - at compile time, addresses are hardcoded into process binaries
  - how to avoid collisions?
  - possible solutions
    - time sharing 
    - static elocation
    - base
    - base + bound
    - segmentations 


 - issues with tiem sharing 
    - problem
      - very very poor performance 
    - better alternitive
      - space sharing (emeory is much larger now)

- idea relocation
  - put os in the highest memory 
  - assume at compile/link time that the process starts at 0 with maximuim address = memory size - os size
  - load process by allocating a contigous segment of memory in which the process fits 
  - the first (smallest) physiscal address of process is the base address and the largest physical address the process can access limit address

- static relocation
  - idea
    - os rewrites program before loading it as a processing in memory 
    - each rewrite for diffreent process uses diffrent addresses and pointers 
    - change jumps, laods of static data
  - issues
    - no protection
      - process can destory os or other processes
      - no privacy 
    - Cannot move address space after it has been placed
        - May not be able to allocate new process

- dynamic relocation
  - goal 
    - protect processes from one another 
  - required hardware support
    - memory managment unit (MMU)
    - MMU dynamically changes process address at every memory reference
      - process generates logical or virtual addresses (in thier address space)
      - mememory hardware uses pgysical or real addresses 
  - needed 
    - hardware relocation registars (base) to virtual address to get a physical address 
    - comapares 
    - see slides. 

