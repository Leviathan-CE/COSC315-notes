# Jernel arrangments 

Monolithic kernel
- entire OS runs in kernel mode 
  - process managment 
  - memeory managemnt 
  - file systems 
  - device drivers 
  - components communicate vai direct functions/sys calls 
- down side 
  - cascading errors 
  

micro kernel 
- kernel only contains minimal functionality 
  - adress spaces 
  - thread managment 
  - inter-processes communication (IPC)
- all other services run in user space 
  - file systems
  - device drivers 
- improves
  - reliability
  - fault isolation
  - security 
- performance can suffer due to IPC overhead 

linux - monolithic 

windows (early) - monolithic 

modern windows - micro kernel  (techinically hybrid)
macOs - hybrid 

most modern more or less are hybrid kernel taking things from 

![alt text](image-31.png)

![alt text](image-32.png)

when pass args in argv the whites space is stripped and each space and each word is its own entry in the array. all values are characters (strings)

agc and argv are there for the entire lif eof the process 
if you wan to convert to numbers then need to convert manually 

argv[argc] = null terminator 

tracking precessses 

OS's maintain 

registar context 
    - when a process is stopped, its registers will be saved
      - program, coutner, stack pointer, gerneral purpose registars
    -  On restart, these registers will be restored (i.e., placing their values back into the actual physical registers) so the OS can resume running the process
• Context Switching


process data structures uses a linked list 

processes control block (PCB) 
- OS data strucutre to keep track of all processes 
- PCB tracks the execution state and location of each process 
- OS allocates a new PCB on the creation of Each process and places it on a state queue 
- OS deallocates the PCB when the process terminates 

PCB 
- contains state (running, wiating etc.)
- process number
- see slides 


process state queues 

- OS maintinas the PCB;s of all processes in state quesues
- OS palce the PCB's of all the processes in the same execution state in the smae queue
- when OS changes the. stat process the pcb is unlinked from its current queue and moved to its new queue 
- the OS can use different policies to manage each queue
- each I/O device has its own wait queue 

fiarness in queueing processes 
fairness from priority 

context switching 
- starting and stopping processes (context switch) is a relatively expensive operation 
- os starts executing a ready a process by loading hardware registers (PC, SP, etc)  from it's PCB
- while a process is running the cpu modifies the program counter (PC) stack pointer (SP) registars etc. 
- when os  stops the process it saves the current values of the registars (PC, SP, etc.) into pcb

![alt text](image-33.png)

![alt text](image-34.png)

be weeary of writting to sdtout one process might overwrite the console output. 

global varables are sperate across processes 

![alt text](image-35.png)

![alt text](image-36.png)

using execlp pr execvp

![alt text](image-37.png)

![alt text](image-38.png)

![alt text](image-39.png)