# memroy continued 

- demand based paging 
  - how do we handle situations where a process is asking for more pages than we have frames for? 
    - should we even allows this?
  - assumpation:
    - virtual address space of a process fit in memory and it assumed it was all in memory 
  - OS ilussions:
    - treat disk (or other bakcing store) as much larger but much slower main memory 
    - analogous to the way in which main memory is much larger but much slower cache or set reistars
  - the illusion of an infinite virtual memory enables
    - process. to be larger than phsyscial memory 
    - process to exeute even if all of the process is not in memory 
    - allow more processes than fit in memory to run concurrently 


## next mid term 
all contnt is vaible upto and including this thursday 12th lab 7 has concepts will need. 
2 coding based questions (atleast semaphore and locks likely tlb)


tlb introduces caching into the system VPN (virtual page ____)

working set - pages frequently ferenced (aka pages in tlb)

# Demand based paged virtual memory 
- demand paging users memory as a chace for the disk 
- page table indicates if the page is on disk or memroy using a valid bit
- once a page is broguht from disk into memory the os updates the page table and the valid bit
- for efficiency reasons memory accesses must reference pages are in memory most of the time 
  - else the effective memory access time will appraoch that of the disk

tlb = Translation Lookaside Buffer 

- key idea: locality 
  - the owrking sest size of a process must fit in memroy 
- The working set of a process is the set of memory pages that the process is
actively using during a given time window
- Working set à the pages a program needs in memory right now to run efficiently

why use demand paging 
- faster start
  - by loading only the nessecery portions of a prgorma into memroy 
- bigger processes
  - processe can now use an address space bigger than the maximuim physical address space presnet on a system 
- more programs 
  - optimizing how many frames are turly needed for a program to run.


- demand paging
  - os loads a page the firsttime it is referenced
    - may remove a page from emeory to make room for the new page
    - process must give up the cpu while the page is being loaded
    - page fualt: interupt that occurs when an instruction refernces a page that is not in memroy 
  - prepaging:
    - os guesses in advance which pages the process will need and pre-laods them into memroy 
      - allows more overlap of cpu and I/O ifthe os guessses correctly 
      - is the os is worng >= page fault
      - errors may result in removing useful pages
      - deifficult to get right due to brnaches in code 
  
mmu = memeroy managment unit 

implementation of demand paging 

- a copy of entire program must be stroed on disk 
  - valid bit in page table indicates if page is in memory 
    - 1 - in memory 
    - 0 - not in memeroy (either on disk or bogus adress)
  - if the page is not in memroy trap, to the os on first reference
- the os checks that the address is valid. if so, it:
  - selects a page to replace (page replacment algorthm)
  - invalidates the old page in the page table
  - stasrts loading new page into memroy from disk
  - context switches to another process while I/O is being done
  - gets interupt that page is loaded in memory 
  - updates the page table netry


- spaw space  (sctrach pad)
  - what happnes when a page is removed from emory?
    - if the page contained code, it could simply remove it since it can be re-loaded from disk
    - if the page contained data it needs to ave the data so that it can be reloaded if the process it belongs to refers to it again
    - spaw space
      - a portion of the disl is reserved for storing pages that are evicted from memory 
    - at any given time a page of virtual memory might exist in one or more of:
      - file system
      - physical memory
      - swap space
    - page table must be more sophisticated so that to knows where to find a page.


when things are loaded and unloaded rapidly from disk - called thrashing 


ptbr = page table base registar

multi level paging 
- a linear page table needs one entry for every virtual page 
  - most process adddress spaces are sparse
- many page-table entries are invalid and wasted
- multi-level paging solves this by breaking the page table into pages
- os allocates page table 

paging isues 
- addiontal memory referencee to look up in page table
  - very iniffiecent 
  - page table must be stored in memory 
  - mmu stores only base address of page table 
  - avoid extra memory reference for lookup with tlb 
- storage for page tables may be substantial
  - simple page table
    - requires PTE for all pages in affress space 
      - entry needed
- 