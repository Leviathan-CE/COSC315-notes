# lec 3 

![alt text](image-21.png)

Traps hadnle by hardware and are synchronous 
interrupts are asycnhronous and are by programs 

PC stadns for program counter  (it poitnts tot the next instruction)

![alt text](image-22.png)

a sys call is not a function but a change of privlege. 

sys call slower then a procedure call, because the sys call has context switching. 

important calls 


![alt text](image-23.png)

![alt text](image-24.png)

when cpu runing into interupt to goes to the end of the instruciton and snapshot the state, then disable the interupt. service the interrupt as short as possible. (if you do not disable the intuerrupt before servicing you can interrupt loop)

![alt text](image-25.png)

what is a process?
- a process is the abstraction of a running progrma (not just acode on disk)
- pricesses are unit of execution and resource ownshio
the allow
- multiprograming: switching between tasks on the cpu 
- isolation: one process can't normally read anothers memeory 
it consits of 
- address space (code, data, heap, stack)
- Execution state (registars, program counter)
- OS metadata (open file descriptors, scheduling info)
tracked with pid (process id) 

when runing a program i am in a shell. 

when usign & in shell, it adds the process detached 

![alt text](image-26.png)

segmenatation falts happen when a process trys to access memeory out side its set location, by the eoperating system. 

![alt text](image-27.png)

the heap is managed by the user. 

virtualize emeory addrress are used when process would try to acess the same location of memory. 

I/O control 

Each I/O device has a little processor inside it that enables it to run
autonomously.
- CPU issues commands to I/O devices, and continues
- When the I/O device completes the command, it issues an interrupt
- CPU stops whatever it was doing and the OS processes the I/O device's
interrupt
- Three models of I/O control: Synchronous, asynchronous, Memory-mapped

![alt text](image-28.png)

