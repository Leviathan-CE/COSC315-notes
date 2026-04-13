# fragmentation 

memory managment nad allocation 
- aas proessces enter the system, grow, and erminate, the os must keep track of which memory is avaible and utilized 
- over time hole gather in memroy 
  - peices of free memory free over time
- FRAGMENTATION 
  - sometimes our code just won't fit
  - definition: free memory that can't be usefully allocated (fragmetnation)
- why
  - free memory (hole) is too small and scattered
  - rules for allocating memory prohibit using this free space 
- types of fragmentation
  - external: 
    - visible to allocator

consider malloc() and free()

splitting and coalescing 

- splitting 
   - when a free block is larger than the request:
       - allocator divides the block into:
          -  allocated portion
          -  remaining free portion
   - remoaining fragment stays in free list
   - requires:
     - updating metadata (size, next, pointer)
     - writing header for allocated block
   - enanbles reuse of larg blocks for smaller requests
 - coalescing
   - when a block is freed if is just added back to free list
   - check neigbhouring blocks in memory
   - if adjacent blocks are free:
     - merge into one larger block
     - update free list accordingly
   - prevents artifical fragmetnation
   - restores large contigoius regions
   - without caolescing 
     - emory appears fragmented when it is actully free
 - next-fit is the best mmeroy managment

- paging 
  - gaol
    - eleminating requiemrn that adderess sace is contigoius 
    - eliminate extern fragmentation
    - grow segmetns as needed
  - idea
    - divid addres sspaces and physical memory into fixed-sized pages
    - process -> divided into pages
    - physical memory -> divided into page frames
    - os tracks free list
  - size
    - 2^n (ie. 4kb)
  - physcial page 
    - page frame 
  
  - page adrres translation
    - how to translate logical address to physcial 
      - hgiher-order bits of address designate page number 
      - lower-order bits of address designate offest within page
  - the last 12 bits of page number 
  - this is a kernel space operation
  - page numbers are loaded separet per process

- see slides 11 tuesday 

page frame is the table in memory

storing page tables 

how big is a typical table? 
32 bit adress
4kB pages
4 byte enteries

we need

page suze = num enteries * size of each enterties

num entereis = num virt pages = 2^n (bits for vpn)

bit for vpn = 32 - number of bits for page offest

= 32 - log_29(4KB) = 32-12 = 20

num enteries = 2^20 = 2MB

but page table size = num enteries * 4 bytes = 4MB and thus is too bit for MMU