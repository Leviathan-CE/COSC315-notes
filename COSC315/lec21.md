# last week talking about groups 

disk manangment 

- placment technique 3 super group
- technique larger block -> fragments (hybrid)
  - lots of waste due to internal framgnetaion
  - the hybrid approach reduces intermal fragmentation due to internal making smaller blocks 

frag exmaple 

- block size = 4096
- frag size = 1024
- 
| bits|  0000| 0000| 1111| 0010|
|---|----|---|---|---|
| | blk1 | blk 2 | blk3 |blk 4|


- revised strategy
  - probmel: file system and files have common root
  - all data in same fs is related in some way
  - trying to put everything near everything else doesn't make any choices
  - Improvments:
    - put more-related peices of data near eachother
- locality VS scalability in FFS
- were to cut the tree and start grouwing into another group. 

- file inodes: allocate in same group with dir
- dir inodes: allocate in new group with fewer used inodes than average group
- first dat ablock: allocate near inode
- other data blocks: allocate near prevoius block

- but what about large files? PROBLEM!
  - single large file can fill nearly all of a group
  - displaces dat afor many small files
  - better to do one seek for large file than one seek for each of many small files.
- then for large files: where to cut the tree and start 
  - define large as required an indirect block
  - start at indrirect ptut block in new block group.


- key points
  - file system consistency:
  - journeraling helps consistency 
  - redundancy helps:
    - perofmrance
    - reliability
    - but introduces a new problem:
      - consistency
  - flash drive ssd's are really good at this

- redundancy:
  - storing the same information in mulitple places
  - purpose:
    - improve performance
    - improve reliability
- consistency
  - all redundant data must agree with each other
  - goal:
    - ensure no contradications in file system
  
- Data redunancy
- definiation: if A and B are two pieces of data and knowing A elmiates some or all B could be there is a redundancy between A and B
- RAID Example 
  - mirrored disk
  - parity blocks
- File system examples
  - superblock: field contians total blocks in fs
  - inodes: field constains pointer to data block is there redundancy between these two types of fields.

- superblock: flied contains total numer o blocks in fs 
- Data = N
- inode: field contains poitner to data block: possible DATA?
  - DATA in {0,1,...,N-1}
  - pointers block N or after are invlaid!
  - total blocksfield has redundanct with inode pointers 

- pros and cons 
  - RAID 1 (full mirroring) 
  - RAID 5 (amortize rwrite cost, instead of total mirror we split a drive across multiple systems)

- reality Redundancy hurts 
  - capacity (need addiotnal information to support)
  - consistency 
    - redundancy implies certian combinations of value are illegal
    - illegal combinations -> inconsitency 

- why is consistency challenging?
  - file system may perform several disk writes to reundant block 
  - in files system is interrupted between writes, may leave data in inconsistent state
  - what can interupt write?
    - power loss
    - kernel panic
    - reboot 

- fixing inconsistency
  - solution 1
    - FSCK (file system checker)
  - strategy
    - after crash scan whole disk for contradictions and "fix" if needed
    - keep fiel system off-line until FSCK completes

- how to tell if a block is inconsistent?
  - read every valid inode + indirect block 
  - if pointer to data block, the corresponding bit should be 1 else bit is 0. 

- FSCK checks 
  - do superblocks match?
  - do directories contain "." and ".."
  - dornumer of dir enteries equal 

- consistency solution 2: journaling  
  - goals 
    - ok to do some recovery work after craash but not to read entire disk
    - do not move file system to just any consistent state , get correc tstate
  - strat
    - atomicity
  - def of atmoicity for concurrency
    - operations in critical sections are not interrupted by operations on related critical sections
  - def of atomicity for persistence
    - collections of writes are not interrupted by crashes

- key eterminology
  - extra blocks are claled a journal
    - need space to store intermediate operations 
  - the writes to the journal are a journal transaction
    - need to be bale to recovery to prevoius state
  - the last valid bit wiritten... see slides.


