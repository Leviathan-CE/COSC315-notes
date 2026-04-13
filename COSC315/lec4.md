# lec 4 

race conditions break locking data so threads acess same data when another is wrttign to it. 

timers and atomic instructions 

an atomic instruction is a CPU instruction that exectues as an indivisible unit
- it iether completes entirely or it does not happen at all
- no interleaving is possible 
No timer intterrupt no context switch, no other core can observe it half-done

atomic instruction are the fundation of correctness in a concurrent system 
- protect shared data
- protect critical sections of code 
- build locks and synchronization primitives
- safely coordinate between processes, threads, etc. 
without atomic instructions:
- timers would cuase corruption
- syscalls could race
- kernels could not be preemptive 

Synchronization
- interrupts interfere with executing processes 
- OS must be able to synchronize cooperating, concurrent processes
- architecture must provide a gaurantee that short sequences of instructions (read-modify,) 
- see slides for more 

virtual memeory 
- virtual memeory allows users to runs progams without loading the entire program in the meory at once 
- instead pieces of the program are loaded as they are needed 
  - each process has its own private virtual address space 
  - addresses between applications may look the same but they are not!!

the OS must keep track of which peices are in which parts of physical memory and which pieces are on disk 

key takeaways 
- privilege levels -> kernel vs users mode
- traps and interupts 
- see slides 

processes in detial 

the os manages a variety of activities 
- user programs 
- batch jobs and comand scripts 
- system rograms: pointers, spoolers, name servers, file servers, network, listeners, etc.

each ofthese activties is encapsulated in a process 

a process includes the execution context (PC, registers,VM, recourses,etc) 
and all the other information the activity needs to run 

a process is not a progam 
- a process is one instance of a program in exectition 
- many processes can be running the same program 
- processes are independent entities. 

programs are static entities on disk 

CPI's execute instructions , not fils 

os must transform programs into active executions 
- creates, deletes, suspends, and resumes processes 
- schedules and manages processes 
- manages inter-process communication and synchronization 
- allocates resources to processe 

users expect many programs to run "at once" 

core challenge: how to share limited CPU's transparently 

![alt text](image-29.png)

exam question why, heap is managed by user (process) and not kernel. 

![alt text](image-30.png)

calling function (procedures) grows the stack 

process I/O setup 

pricess creation involves more than loading code and memory 

in unix systems each new process starts with. three descriptors 
- stdin (0): standard input
- stdout (1): standard output 
- stderr (2): standard error (go to the same place as stdout (1) but are diffrent color.)
these are typically connected to the terminal by defualt \enables programs to: 
- read user input without explicit setup
- print output and errors immedtialy 
abstracts device-specific details behind file descriptors 
- provides a uniform I/O interface 
- supoorts redirection and piplines wihtout modifying programs. 

wait() will be important with shell next week. 