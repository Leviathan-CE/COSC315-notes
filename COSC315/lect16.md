many invalid PT enteries 

valid bit = vslid mapping between PFn and VPN 

## compact table 
- use more complex page tables instead of just bug array
- any data structure is possible with softawre managed TLB
  - hadware looks for VPN in TLB on every memory access
  - if TLB does not contain VPN TLB miss
    - trap into OS and les OS find VPN>PPN(PFN) translation
    - os notifies TLB of VPN>PPN for future accesses 
  

  table mamangemnt appraoches 
  - inverted page table
  - segmeted page tables
  - multi-level page table
    - page the page tables
    - page the page tables of page tables 
## inverted page table 
- only need entries virtual pages w/ valid phsysical mappings
- naive appraoch
  - search through data structure <ppn,vpn+asid> to find match
    - too much time to search entire table
  - better:
    - find posssible matches entries by hashing vpn+asid
    - smaller number of enteries to search for exact match
  - mananging inverted page table requires software controlled TLB

for hardware controlled TLB need well defind simple approach. 


## segmented appraoch 
- divide address space into segments (code heap stack)
  - segment can be variable length
- divide each segment into fixed size pages
- logical address divided into three portions
- implmetnation:
  - each seg has a page table
  - each segment track base (physical address) and bounds of page table for that segment
## mulit level page table
- 30 bit adress (outer page 8bit, inner page 10 bits, page offest 12bits)
- used in x86 architectures (hardware walk known structure)

paging issues
- os goal
  - support processes when not enough physical memory

virtual address space mechanisims 
- each page in virtual adressspace maps to one of three locations
  - phsycial main memroy
    - small fast expensive
  - disk
    - large slow cheap
  - nothing (error)
    - free

![alt text](image-2.png)

 topic 14 is cut off for midterm 2. 