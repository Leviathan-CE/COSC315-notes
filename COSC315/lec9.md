# semaphore

you can do much of this with mutex. 
- why locks are not enough 
  - who may enter a ctirical section?
- condition var answer
  - when is it dsafe to proceed?
- semaphores combine both ideas into one primitive

key idea 

dijkstra and colleagues invneted the semaphore as a single primitive for all things related to synchronization (the one ring) semaphores can be both locks and condition varaibles. 

link to repo with code samples from lecture. 


# the semaphore

- interger vale synchronization
- supports two atomic operations
  - sem_wait()
    - (p,down)
  - sem_post()
    - (v,up)
- value represents avaible permission to proceed 
- can be used with both threads and processes 
- locks vs semaphores
  - lockas 
    - binary state
    - ownership matters
    - enforces mutaul exclusion
  - semaphore
    - interger state (0,1,2,3...)
    - no ownership
    - controls how many threads may proceed. 
- locks restrit acces semaphores regulate flow. 


- sesttign up semaphore
  - include <semaphore.h>
  - shared onlin the smae proess
  - sem_t s;
  - sem_init(&s,0 (shared by process) ,1 (init value));
  - sem_wait() decrements the value
  - sme_post() increment,
    - if there is a thread wating to be woken will wake it. 

careful with scope of local vars. they go to stack and disapear. 9non presistent must use malloc or calloc if you use var aoutside the local it cause all to point to the same value. 

# prodceedures/consumers

- used shared buffer between threeads
  - producers add (generate some data)
  - consumers remove (process data)
  - shared recourses (need to protect agianst race condiations)
  - issues? (assuming that P/C are long running)
    - too full
    - too empty
  - CV/s can be used to hint a state change has occcured
    - no guarantee that when the woken thread runs, the state will still be as desired
  - masa semantics:
    - a signal only notifies a wiating thread
    - when it wakes it must recheck the condtion becuase the condition is not guaranteed to still hold. 

semaphhore are considered condition varaibles

