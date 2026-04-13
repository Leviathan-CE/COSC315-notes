# exam diffrernt 

parsing problems   
give statments put into the correct order.   
looking to understand whats going on.   
there are staments that are not goign to mke snese or there to throw you off.   
no cheat sheets. 

not going to be as difficult but no cheat sheets. cutoff for midterm materail tonight lect topic 7a and 7b. 

topics will be posted 
exmaple code will be avaible. 

office hours on tuesday 

lab 4 is stadnalone. 


# lect 7a 

buying milk   (wait for the correct Note)

wait for the correct note 
```
//thread A
leave note a 

//instead of while do a wait instead to not take up resources. 
while(note b )
    do nothing 

if (nomilk)
    buy milk

remove note a 

//thread B
leave note b
if(noNote A)
    if(noMilk)
        buy milk
remove not b
```

we can make solution simpler and scalable 


## launages support for sync

- locks
  - one process holds a lock at a time
  - does it critial section
  - releases lock
- semaphores 
  - more genral version of locks 
- monitors 
  - connects shared data to sync

all these require hardware support and waiting. 

## Locks

- locskc prived mutal exclusion to shared data with two atimic routines
  - lock,aquire: wait until lock is free, then grab it
  - lock.realease: unlock and wake up any thread waiting in aquire
- rules for using a lock
  - always acquire the lock before accesing shared data 
  - alaways release ethe lock after finishing with shared data
  - lock is initially free 

the new lock appraoch
```
//thread A
lock.aquire()
if(nomilk)
    buy milk
lock release

//thread B
lock.aquire
if (nomilk)
    buy milk
lock.release

```

|what we have | waht we want| 
|----|----|
|low-level atomic operations (hardware) | laod/store interrupt disable test&set|
high level atmoic operations (software) | lock monitors semaphores send and recieve|


## atomic read modify wirte instructions 
- atmoic read modify write instructions atmoically read a value from memory into a rgistar and wirte a new vlaue 
- striaghtforward to implment simply by adding  new instruction on a uniprocessor 
- on a multi processor the processor issuing the instruction must also be able to invalidate any copies of the values the other processoes may have in their cache ie. the multiprocessor must support some type of cache coherence

examples
- test and set
  - most architechures read a value write "1"  back to memory 
- exchange 
  - (x86) swaps value between register and memory
- campare and swap 
  - (68000) read value, if value matches register value il, exchange register r2 and value


general load and store are not atomic
- race conditions are possible where both threads have flag and 

## spin lcoks with test and set 
example 
with busy wait 
```

int testandset(int *old_ptr, int new){
    int old = *old-ptr; //fetch old vlaues at old ptr
    *old_ptr = new;     //store 'new' into old ptr
    return old;         //return the old value
}

typedef struct __lock_t{
    int flag;
} lock_t

void lock(lock_t *lock){
    while(testandset(&lock->flag,1)==1){
        //spin wait do nothing
    }
}

void init(lock_t *lock)
{
// 0: lock is available
// 1: lock is held
lock->flag = 0;
}

void unlock(lock_t *lock)
{
lock->flag = 0;
}

```

spin locks 
- correctness
  - spin lock provide mutal exclusion
  - only one thread can enter the critical sections at a time so correctness is satisfied 
- fairness 
  - spin locks proivde no fiarness gauntees 
  - a waiting thread may spin lock indefinately 
  - starvations is a possiblity
- single cpu
  - very poor performance 
  - if lock holder is preempted
    - other threadsd spin useully
- mulit cpu
  - Reasonable performance
  -  Spinning occurs on a different CPU
  - Effective when:
  - Critical sections are short
  - Threads ≈ number of CPUs

spin lcok primitive in gcc
atmoic_flag_test_set_explicit() //in stdatomic.h

automatically sets flag and returns the old value
- used to implement spin locks
- loop until prevoius value was false 

```
void acquire_lock(){
// Loop until the flag is successfully set and the previous value was false (unlocked)
while (atomic_flag_test_and_set_explicit(&lock, memory_order_acquire)){
// Spin (wait) while the lock is held by another thread
}
}

```

Memory Ordering: memory_order_acquire
-  Contant that prevents reordering after the lock is acquired
- Ensures:
  - Reads/writes in the critical section
  -  See updates made by the previous lock holder
  -  Pairs with memory_order_release on unlock

-pthread (inlcude the posix thread liberary) in terminal 

## take abreadth 

- hardware atmoic gives us correct locks 
  - a major problem remains where other threads may psin endlessly, wasting cpu
- yield (system depended) is simply a sys call that 
  - moves the caller from running state to ready state
  - promaotes another thread to running
  - yielding thread essentially de-schedules itself
- why this still breaks down (100 threads)
  - onethreadds holds lock and is preempted
    - other 99 threasd (1) try lock (2) see it held, (3) yield
  - scheduler cycles through 99 threads before lock holder 
- yielding is faster but still a spin wait. 

we can go to sleep instead of waiting as best option. 

park() and unpark(thread id) puts a thread to sleep
que based

How the Lock Works
-  Fast path:
   - Acquire lock if free
- Slow path:
  - Add thread ID to queue
  - Sleep (park)
- Unlock:
  - Wake next waiting thread
  - Directly hand off lock (no intermediate unlock)
- Lock that
  - Puts a caller to sleep if it tries to
acquire a held lock
  - Wakes it when the lock is free
- Thread blocks until explicitly woken
- Uses OS support (park / unpark, futex)
  - Minimal CPU waste
  - Scales under heavy contention
- Can enforce fairness

Lock is passed directly to next thread → flag is not set to free in between

linux: futex (fast uerspace mutex)
- kernel prmitive futex()
- used internally by 
  - pthread_mutex_lock()
  - pthread_cond_wait()

posix conditon varaibles 
```{c}
pthread_cond_wait()
pthread_cond_signal()
pthread_con_braodcast()
```

running and jioning 
- parent wants to wait until child finishes
- requires 
    - a shard state var
    - a mutex to protect it
    - a condition to sleep/awake
      - wait() -> put thread to sleep
      - signal() -> wake a thread


