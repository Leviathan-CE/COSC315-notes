# lec 6

threads 

MFLQ put falls 

starvation - too many high priotirty jobs / interactive jobs -> cpu ound jobs may never run 

Gaming - a job can game the system always getting the high priority 

phase changes - cpu bound later becomes interactive (needs away back up) 

fix 1 piority boost 
choose a value s (vo doo constant) every s units in time all jobs get boosted to high pirotiy 


fix 2 better accounting 
- denote once total allotment is used even when across many burst 
- replace reset I/O with track CPU time used at each level 
- rule 4 
  - once a job uses its allotment at that level in pattern) demote it
  - stops the 99% of quantum then I/O gaming trick

if you want a policy to be robust, measure the resource you are protecting (cpu time) 


MLFQ summary 
- pratical leanred shceduler: repsnsive + decent turnaround
- rules:    
  - hgiher poirtiry runs first
  - same priority -> round robin (queue quantum)
  - new jobs starts at the tops piority 
  - after allotment at a level -> demote (even across bursts)
  - every S time -> boost all jobs to top (aviod starvation / phase changes)


fairnes vs control
- traditional schedulers force focus on:
  - fiarness -> everyone get equal slices (round robin)
  - control -> some processes are "more important" (poinrity scheduling)
- but priotiy scheduling introduces. starvation, and round robin give no way to express importance 
- what we really want is: 
  - proportional fairness 
  - adjustable importance 
  - no starvation 
  - simple accounting 

probabliistic models for scheduoing 

proportional share scheduling group
- instead of "finish fastest" each job/user gets a target fraction of cpu 
- a reoucse distrobution problem not a rigid queueing problem 
  - longterm fairness, not strict short term ordering 
- userfule for fiarness, multi-tenant system and virtulatization 
- two classic approaches:
  - lottery (randomized)
  - stride (deterministic)
- the goal is try to get the process on cpu with minimal accounting. 


lottery shceudling 
- tickets represent share ->random draw each time slice 
- each job has tickets; fraction of tickes ~ fraction of cpu time 
  - proportaional to number of tickets (all jobs get atleast 1 ticket to avoid starvation)
  - short jobs get more
  - long jobs get less 
- each quantum
  - pick a random winning ticket -> run a job
- probabisitic 
  - short intervals can be "unfiar" long run converges
- it is great at solving gaming problem and lightwieght, and fast

stride scheduling 
- exact proportainality vai stride + pass counters 
- each job has stride = (large constant) / tickets
- maintian pass value
  - always run job with lowest pass, then pass += stride 
- guearantees exact proportions over a cycle (unlike lottery's randmoness)
- downside
  - needs global state: new job insertion must set a reasonable pass value. 

linux CFS (fiar schduelier **) 

- fair share in practice
  - virtual runtime + effeicent data strcutures
- track vruntime
  - processses that ran less (or have higher wirght) ahve ower vruntime
  - paick runable process with lowest vruntime next
- dynamic slice
  - sched_latency / n but never below min_granularity
- wieghts via nice
  - aps nice -> wieght cvruntime scaled by weight
- effeciecny
  - runnable tasks stored in a red-black tree (O(log n) ops)
- sleeping tasks - to avoid jobs monopolizing cpu CFS adjusts a woken job's vruntime near the current minimum. 

![alt text](image-49.png)



threads

![alt text](image-50.png)

![alt text](image-51.png)

![alt text](image-52.png)

![alt text](image-53.png)

![alt text](image-54.png)

![alt text](image-55.png)