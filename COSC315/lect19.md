# final 2 dys after las t day of class 

worklaod performance for mechanical hd 

- seeks slow
- rotations slow 
- transfers are fast 
- what kind of workload is fastest for disks

imrpovment: track skew

lba (logical block assigment)

- when reading diganolly in sequennce has to do full rotation before able to read even though the next block is exactly on after the prevoius block
- other improvments: ZBR (zoned bit recording) is were there are more sectors on outer tracks.
- other improvments: cache buffering
  - drive may chache both reads and writes
    - os caches data too
  - what advantage doe s caching in drive have for reads?
  - what advantage does caching in drive hav efor writes?
  - disks contain internal memory (2MB-16MB) used as cache
  - rea-aheaad: track buffer
    - read contents of entire track into memory during rotational delay
  - write cahcing with volatile memory 
    - immediate repoting: clam written ...

... see slides 


# file systems 

key points 
- programs need to access presistent data
- disk is just blocks -> no strucutre
  - how to name files?
  - what are inode numbers? (unix linux)
  - how to lookup a file based on pathname?
  - what is a file descriptor?
- how can special requirements be communicated to file system (fsync)?



how to organize data in some fashion 

how do we map a human readablepath -> actual data on disk.

what is a file?
- array of presistent byte that can be read/write
- file system consists of many files
  - refers to collection of files 
  - also refers to part of OS that manages those files
- files need names to access corrct one
- three types of names
  - unique id: inode numbers
  - path
  - file descriptor

inodes and inode numbers 

inode is data structure in UNIX-like file system that stores metadata about a file

  -  maintians a pointer to its data blocks (mapping from a file abstraction to physical dosk blocks)
  - filename is stored seprately in directory enteries 
  - each file has exactly one inode number
  - indoes are unique (at given time) within file system
  - diffrent file system may use the same number
    - numbers may be recycled after deletes
- see inodes via "ls -i"; see them increment 


superblocks

- in unix fiel systems the super block is a specials disk block(s) for meta-data
- super blocks are stored on known locations
  - super blocks store inodes sequentially
- inodes have fixed size and are preallocated
  - locations o inodes i:
    - block# = [size of inode*i]/blksize
- super blocks are usually located on disk location 0. 

fat (file allocation table)

when dealing with inodes and difrrent processes indoes are shared cna cuase problems 

paths with inodes 

- needs to be generalized 
- directory tree instead of single root directory
- only file name needs to be unique
  - /usr/rpaulson/file.txt
  - /tmp/file.txt
- store file o inode strucutre 

when a filename starts with '/' it meeans you start at the root directory 

pread
and pwrite in c 

disadvantages

    - expensive traversal
    - gaol: traverse once

file descriptor (fd)

- idea:
  - do expensive traversal one (open file)
  - store inode in descrptor object (kept in memory).
  - do read/writes vai descriptor, which tracks offest
- each process:
  - file-descriptor table contains pointers to open file descriptors
- integers used for file I/O are indexes into stable
  - stdin: 0
  - stdout:1
  - stderr: 2
- file descriptors are an index into per process table of open files.


int fd1= open("file.txt")

actual code
int fd = open(char* path,int flag,mod_t, mode).   
read(int fd, void buf*, size_t nbyte).    
write(int fd, void*buf,size_t nbyte). 

advantages string name,
 hiearchical.   
traverse once.   
diffrent offests percisely defined.   

there is no system call for deleting files!

indoe(and associated file) is garbage collected when there are no references (from paths or fds)

a flag tells the location is avaible no actaul deletion of data. 

paths are deleted when: unlink() is called 

fds are deeted when close() or process quits  (no reference [not actual deletion]) inode is still there 

comminuating requirments 
fsync

- file systems keeps newly written data in memory for a while
  - write buffering improves performance (why?)
  - but what if system crashes before buffers are flushed?
- if applications cares -> fsync(int fd) [flushes cache to disk]
  - C/forces buffers to flush to disk and (usually) tells disk to flush it write cache too
  - makes data durable 

renaming files 

rename(char *old, char *new)

- delets an old link to a file
- creates a new link to a file


file system is another layer of absraction -> disk reality 

- a file is jsut a array of perisitent bytes 
- but idsks are just block -> no inheritence structure 
- osmust map:
  - file absraction -> phsycial disk blocks 
- similar to memory:
  - virtual -> physical(paging)
  - file -> disk blocks 
- what is a file? (remoinder)
  - three types of names
    - unique id: inode numbers
    - path
    - file descriptor 
- inode 
  - unique number name for file system to use
  - records meta-data about the file
- path
  - easy for poepl to remember
  - organizes file in hiecary 
- file descriptor 
  - avoid frequent traversal of paths
  - remember ...

- 1. on disk stucture 

- peristent storgae 
  - given: array of blocks on disk
  - want: a structure to map files to disk

goign fro mframe number to some locatin on disk (disk block)

- many diffrent approaches 
  - contigoius 
  - extent-based
  - linked
  - file-allocation tables
  - indexed
  - multi-level indexed 
- no manamgnet for drive is possible 

- extent based approach
  - tkaing blocks on disk and grouping them together into super pages
  - can make it look like segmetned meemory model 
  - dont' ahve to hae the same size of super pages
- linked 
  - using linked list 
  - acess O(n) 
- FAT (file allocation tables)
  - does use llinekd list
  - linking the inode instead of the data 
- indexing
  - hashmap 


contiguous allocation

allocate each file to contigous sectors on disk 

- meta-data:
- OS
- mythicalm man month 
  - fred brookes 
- oss allocates by finding suffiecnt free space 
  - must predict future size of file: should space be reserved
  - example: IBM
- in linear disk - O(n)


- seek cost for sequentiual acess is slow 

- small # of extents 
  - allocate mulitple contiguous regions (extents) per file
  - meta-data:
    - fragmentation: not as bad still exists 
    - ability to grow: not bad 
    - seek cost: track were extents are and the size 
    - extent size imacts perormance 
    - sequential acess still good performance 
    - still simple calculation
    - larger overhead than contigous but not by much 

- linked allocation 
  - link-list
    - meta-data: were block is, and maintian were next block is. 
    - fragmetnation: not external fragmetnation (internal? don't care about)
    - ability to grow: can grow easily 
    - seek cost: depends on the layout 
    - speed for rnd acess: very very poor
    - wasted sapce: waste pointer per block
- file alloation tables (FAT)
  - linked list appraoch 
    - instead keep tracks of a FAT table (of pointers to disk blocks)
    - draw corrseponding FAT able?
  - comarision to linked allocation:
    - cons: read from two disks locations for every dat aread
    - pros: cache FAT in main memory 
      - advantage: greatly improves random acess 
- indexed allocation: 
  - meta-data:
  - allcate spacce for poitners at file creation time
  - advantages:
    - no external fragmnetation
    - files can be easily grown up to max file size 
    - supports random acces 
  - disadvantages
    - large overhead for meta data 
      - wastes for unneded pointers (most files are small)
  - can imrpvoe to fixed-array mapping multi level mapping same as memory 
  - multi level indexing sues a Tree (not binary or red black but some other tree)

- flexible # extents 
  - mordern files ystems 
    - dynamic mulitple contigous regions (extents) per file
      - organize extents into mulit level tree structure 
      - each leaf node: starting block and contigous size 
      - min meta data overhead when have a few extents 
      - allows growth fixed number extents 
      - fragmentation : both possible
      - ablity to grow: can grow
      - seek cost linear: still good
      - speed rnd access: some can be depednign on size 
      - wasted space for meta-data: relatively small overhead.


