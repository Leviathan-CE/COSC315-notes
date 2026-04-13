# lec 5 

Scheduling stradegies 
- scheduling decisions directly affect 
  - perforance 
  - responsivness
  - fairness
- diffrent workdloads require diffrent scheduling policies 

multiprograming 
- runing more than one process at a time enables the os to increase system utilization and throughput by overlapping I/O and CPU activities 

high level - longterm scheduling (want to be responive and complete)
for focus for this lecture is - short term scheduling. 

schedulers must take trad-offs: turnaround time vs respnse time vs fairness 

short term scheduling 

kernel runs scheduler atleast when
- a process switches from running to waiting
- an interrupt occurs or 
- a process is created or terminated 

non-preemptive system
- scheduler must wait for one ofthese events 

preemptive systems
- scheduler can interrupt a running process 

goals 
- minimizee average response time 
- minimize varaince of repsonse time 
- maximizee throughput
  - min overhead
  - efficeint use of resources 
- minimize wiat time 


Key scheduling consideration 
- CPU utilization
  - percentage of time that the cpu is busy 
- throughput 
  - number of processes completeing in a unit of time
- turnaround time 
  - length of time it takes to run a process from initializtion to termination including all the waiting time
- waiting time 
  - total amount of time that the process is in the ready queue 
- reposne time
  - time between the process first being scheduled nd first being executions

workload assumption and metrics 

work load 
- assumptions about the processes running in the system 
- critical for building policies -> the more you know the better your polices can be (potentially) 

to type of work looads 
- sys calls 
- lots of operations 

core scheduling metrics 

turnaround time (performance):
- $T_T = T_{completetion} - T_{arrival}$
response time:
- $T_R = T_{first_run} - T_{arrival}$

turnaround ~ "batch performance" (finihed jobs quickly).    
response ~ "interactive feel" (start quickly).  
fairnes often conflicts with turnaround
- jains fiarness index
  - metrics (0 unfair , 1 fair)

way to schedule 

FIFO (first in first out)

![alt text](image-40.png)

![alt text](image-41.png)

FIFO 
- pros
  - simple
- cons
  - average wait time is highly varaible as short jobs may wait behind long jobs
  - may lead to poor overlap of I/O

SJF (shortest job first)

![alt text](image-42.png)

![alt text](image-43.png)

![alt text](image-44.png)

![alt text](image-45.png)

![alt text](image-46.png)

there is no actaul good solution, but because we never know the true length of the jobs we can never know the actual best solution.

![alt text](image-47.png)

![alt text](image-48.png)