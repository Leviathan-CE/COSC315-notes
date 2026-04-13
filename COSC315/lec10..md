
 - why locks are not enough 
 - consumer producers 
   - with semaphores + crit section
   - make sure to lock only the critcal 
   - avioding deadlock 
   - do not hold mutex while wiating 
   - reduce lock scope 
   - correct semaphore ordering matters 
 - the dining philosophers 
 - problem setup
   - five phils sit around a tables
   - five forks one between each pair 
     - each fork only be held by one phil t a time
   - to eat a phil needs (they need both forks)
     - left fork
     - right fork
   - phil alternate between
     - thinking
     - eating 
- concurrency introduces resources compitention 
- when multiple threads request limited resources, the system must decide
  - prevent deadlock
  - detect and recover
  - avoid unsafe allocations
  - or simply ignore it
- key questions
  - what excatly is dealcok
  - how is it diffrent fro mstarvation and live lock
  - how do we detect deadlock
  - how doea the bankers algorithmavoid unsafe tates
  - hat deao a real osctually do

focus 
- atomic violations 
- order viloations 
  - doing some init, not controlling threads well
- deadlock handling 
  
dealock 
- can occur when eeveral threads compete for a finite number of resources simultanoutly 
- deadlock prvention
  - algs check resources request and possibliyaviablity to prevent deadlock
- deadlock detection detection
  - find intances of dealock when threads stop making progress ries to recover
- starvation
  - occurse when a thread wiats indefinatly for some reouces, but other threads are actually using it (making progress)
- livelock
  - occurs when threads are not blocked but they are continually reacting to eachtoehr in a way that prevents progress. 

deadlock criteria
- mutal exclusion
- hold and wait
- non prem-ption
- iruclar wait
remove any of these and eadlock can no longer occur. 

bankers algorithm for deadlock prevention 

- bankers alg: dynamically whether granting a request could lead to dealock and refuse unsaffe allocations
  - grant a request onnly if the system remians in a safe state
- requires knowldege of 
  - maximuim reources needs
  - current allocations
  - aviable recoures 
  
safe sate just meanss there are not ctive dealocks 

the bankers alg just find a safe sequence 

rules for banker alg 
- ahdnles multiple instances of the same resource
- force threads to provide 