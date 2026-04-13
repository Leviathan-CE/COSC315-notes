# lec 12 

- base + bound (limit registar)
  - size of this process's virtual ddress space 
  - sometimes defined as a largest physical address (base + size)
- os kills process if process loads/stores beyond bounds.

- when you go outside the bounds the os kills the process, causing a seg fualt. 

- abse and bounds advantage 
  - provides protection (both read an write) across address space 
- supports dynamic relocation
  - can place process at diffrent locations initially and also move address space
- note: still need contigoius memory (needs continous without sepration)
- simple inexpeisive implementation
  - few registars 
- disadavatages 
  - each process must be allocated contigoiuly in physical memory 
    - must allocate ememory that may not be used by process
  - no partial sharing
    - cannot share limited parts of address space/code must fit
  - as processes enter the system, grow, and terminate, the os must keep track of which. does what 

## managing processes

- context-switch
  - add base and bounds registars
  - steps
    - cahnge to privliged mode
    - savebase and bounds regisars of old process
    - laod base and bounds registars of new process
    - change to use mode and jump to new prcess
  - what if don't change base and bounds registars when switch?
  - protectionrequirement 
    - user process cannot change base and bounds registers
    - user process cannot change to priviliged mode. 

## segmetnation

- divide address space into logical segments 
  - each segment corresponds to logical enitty in address space 
    - code, stack, heap
- each segment can independently 
  - be placed seprately in physical memory
  - grow and shrink
  - be protected (seprate read/write/execute protection bits)
- process now specifies segment and offest within segment
- how does process designate a partiucal segment?
  - use part of logical address 
    - top bit of logical address select segmetn
    - low bits of logcial address select offset within segment 
- you mask with 1's or 0's and us bit wise and then bit shift 

see segemtnation implemtnatio nfor detials. 
remeber how to add sub hex decimal for binary. 

advantages
- enables spare allocation of address space 
  - stack and heap can grow indepentantl 
  - heap: if not data on free list, dynamic allocator requests more for mos
  - stack: os recognizes refernce outside legal segment, extends implicity
- diffrent protection for diffrent segments
  - read only status for code
- enables sharing of selected segmetns 
- supports dynamic relocation of each segment 
  
- diasvatanges
  - each segment must be allocatd contigoiusly 
  - May not have sufficient physical memory for large segments

## key points

prevoiusly it was aasumed memory could be allocated contigoiusly 
- real systems allcate and free memory dynamically 
- over time:
  - hoels appear
  - memory becomes fragmetnated
  - large requests fial even when total free memeory is suffiecient
- managing vairalbe-sized memory 
  - how do we manage free meemory 

## meemroy managment and allocation

![alt text](image-1.png)

fragmentation 
- somtimes our code just won't fit
- definition: free memory that can't be usefully allocated (fragmentation)
- why?
  - free memeroy(hole) is too small and scattered
  - rules for allocating memory
- types of fragmentation
  - external
    - visible to allocator 
  - internal 
  - 
    - visible to quester 