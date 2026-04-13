# flash memory 

barriers and ordering 

- use barriers at key points in time
 - before jounral commit, ensure journal transaction enteries complete 
 - before checkpoint, ensure journal commit complete 
 - before free jounral, ensure in-place updates complete
 
checksum optimization

- order 9-12 barrier 4,6 barrier, 12
- in last transaction block, store checksum of rest of transaction
  - 12 = chsum(9,10,11)

- fix 4: write buffering optimization
  - after jounral write, there is no rush to checkpoint
    - if system crashes, still have persistent copy of written data!
  - jounraling is sequentail, checkpointing is random
  - solution? delay checkpointing for some time
  - difficulty: need to reuse jounral space
  - solution: keep many transaction for un-checkpointed data

circular buffer is the solution 

- keep data also in memory until checkpointed on disk
- checkpoint and clean up 

fix 5 : logical journal

- logical journals record changes to bytes not contents of new block. aka only changing what actaully changes
- on recovery take logner but reduces memory needed to use 

how to avoid writing all disk blocks twice

- observation
  - some blocks are less important
  - strat: journal all metadata including
    - superlbocks, bitmaps, inodes, indirects, directories
- for regular data write it back whenever .. see slides 

solid state drives 

- why flash not just a faster disk?
- why does erase-before-write make ssd design tricky
- what exactly does the flash trnsaction layer (FTL) do?
- why do garbage collection, mapping, cost, and waer leveling dominate ssd design?
- why are ssd's faster than hdd on random i/o but not fully replace them. 

- topics:
  - flash meduim
  - raw operations
  - FTL
  - GC+mapping
  - Wear + cost/perf

write application 

when ssd gets full thigns slow down. 

flash cannot overwrite in place forceing ssd to use clear before write. 

no moving parts in flash memory 

it uses quantum tunnelling to store data. 

write amplification is major problem when idsk gets full

flash memory organization

- flah memoery are organized into banks or planes containing many cells
- a plane is accessed in two sizes:
  - pages
  - blocks(erease blocks)
- typical sizes (vendor/part specific)
  - pages are a few KB (4kb)
  - block are much larger (128KB or 256KB)
- important -> these pages and blocks are flash terms
  - not the same thing as VM pages or disk blocks

- raw operations 
  - read(page)
    - fast and random access
  - eraese(block)
    - expensive
    - reset all bits in the block to 1 and destorys the old contents
  - program(page)
    - after erease chagess some 1 and 0s to write disered page
    - once page a page has been programmed it cannot generally be re-progrmamed in place.
  - due to granurlairty prevents the direct block writes because there might be data in a page that need to stay but we cannot just write directly to a page.
- have to write page in order 

- flash perormance nad relaiblity 
  - read latnecy is good relitively uniform across the deice
  - program latency is higher and get worse as more bits are packed into each cell
  - eraese latency is significant
    - ssd rely on parallelism and careful policy to hide it.
- concerns
  - cells wear out from repeated program cycles
  - 100,000 P/E for slc
- other issue:
  - read or write disturbance -> nearby pages can suffer bit flips during reads or programs 
  - want erase blocks to have relativeyl uniform waer. 

- over pervision (extra memory) then whats listed to increase life span
- ecc (error correcting code)

translates 

- logical block reads -> physical page reads
- logical block writes -> flash reads/programs/ereases plus mapping updates
- logical block identity -> current physical location on the flash
- delet logical ranges -> oppertunities to stop preserving stale data it must be persistent and durable

direct mapped FTL

- pretty much same as linear page tables 

log structured FTL

- logical paging more tree like from memeory section 
- reads consult map write append tpo the log and update the map
- avoids repeated block-sized read-modify-write sequences
- data is always being written to free area

when loose data has in OOB (out of band)
- ecc
- page table mapping
- time stamp

garbage collector
- overwritting logical block writes a new version elsewhere
- the old physcial page (dead locks) still exist but no longer holds the current version
- those dea old version occupy sapce until reclaimed -> blocks need to be reclaimed to create free space 
- collecting garbage
  - picka block with some dead pages
  - read the live pages form block
  - write those live pages somewhere else in the log 
  - erase the old block
