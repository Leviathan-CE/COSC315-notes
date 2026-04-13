# threads into walks 

the life of a thread 
- thread life cycle basics 
  - threadds are created explicitly using pthread_create() and run a specified function concurrently with the creatore
  - threads terminate either by returning from thier start function or by calling pthread_exit()
  - other threads can wiat for completion using
  - pthread_jion() similar in sprirt to wait() for processes

POSIX threads (pthreads)
- POSIX threads provide a portable, low-level interface for creating and coordinating threads on UNix-like systems 
- the api exposes mechanisms but not policies or guarantees of correctness 
- light wieght
  - much less overhead than creating process
  - requires fewer system reoucres
- effieceint communications/data exchange
  - for the pthread there is no intermediate memroy copy required because threads share the same address space within a single process 
  - there is no data tranfer as it can be efficient as simply passing a pointer 
- shared memeroy is the defualt 
  - all threads in a process share the same address space 
  - local variable live on a threads private stack, but heap and global data are shared 
  - the api does not prevent unsafe access to shared data so that is the programmers responsiblity 
- sybchronization is explicit 
  - POSX provides mutexes for mutual exlusion and condition varaibles for coordination (you need to use them)
  - locks must be acquired and realsed explicitly fialing to do so correctly leads to race or dealock
  - api assumes the programmer understadns when and why synchronization is required. 
- the library has about 100 functions (we are just using a few) 

creating  threeads 

to create a thread a pthread_create() fucntion is used that needs four arguments
- thread varaible (holds the reference to thread)
- thread attribute (specifiies the min stack size to be used)
- fucntion to call when threads starts
- arguments to pass to fucntion
  

![alt text](image-56.png)

see slide after this for example making thread. 

Race
- a race condition 
  - exiting before threads exi t
  - time for threads to complete
- we want each child threads to compelte
  - insert a delay in the parent 
  
![alt text](image-57.png)

issues with example 2 

this code does not really meet the objectives 
- not safe to relay on. 

allowing the threads to terminate 
- the pthread_join() 

![alt text](image-58.png)

order of operation is still not guaranteed with pthread_jion()


![alt text](image-59.png)

the mUTEx

threads are lacking sybchronixation 
- i.e who gets to run/access things first 


![alt text](image-60.png)

![alt text](image-61.png)

![alt text](image-62.png)

![alt text](image-63.png)

sybchronization
- mutail exlusion
  - progress (no deadlcok)
  - fairness (no starvation)
  - reasonable performance
- protecting critical sections 
- locks
- sybchronizatin primitives are required to ensure that only one thread executes in a critical section at a time. 

![alt text](image-64.png)

![alt text](image-65.png)

![alt text](image-66.png)