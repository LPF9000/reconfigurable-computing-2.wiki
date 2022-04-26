# Race Conditions
## What is a race condition? 

Race conditions are when two expressions are scheduled to execute at the same time, and if the order of the execution is not determined, then a race condition occurs. In other words, a race condition is non-deterministic behavior created by a variable written to and/or read from by multiple threads simultaneously. 

## Common Race Conditions
### Race #1 Blocking and non-blocking assignments

Race #1 is the most common race. When there is multiple threads running in parallel synchronized to the same clock edge, there is a race between reading the old value, or the updated value from a blocking assignment. 

GUIDELINE FOR TESTBENCHES: when one process reads a value that another process writes, the write should use a non-blocking assignment to avoid the race conditions. 

``` 
x = i
```
changed to:
```
x <= i
```

#### Race #2 Continuous Assignments

There is no deterministic order when using continuous assignments. Whenever the right-hand side of the operand of a continuous assignment changes, it assigns it to the left side. But if there is another process also making changes, there is no guarantee when the left-hand side will update. 

#### Race #3 Reset Race

Changing the reset should be done with a non-blocking assignment, reset gets updated at the end of a time step, so when a block reads reset, it will always be the previous value. This also has the effect of not setting/clearing the reset until the next clock cycle.

One way to think of non-blocking assignments that are synchronized to a rising clock edge is that they will always get updated just after the clock, so that anything read front he modified variables will always get the old value. 
