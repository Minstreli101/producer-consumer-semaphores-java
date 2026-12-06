# Producer-Consumer With Semaphores (Java)

A solution to the bounded-buffer problem using threads and my own semaphore class.

## What it shows
- Producer and consumer threads sharing a fixed-size buffer
- A custom semaphore (`Semaphore/Mysemaphore.java`) to block when the buffer is full or empty
- No race conditions, no busy waiting

## Run
```
javac -d out $(find src -name "*.java")
java -cp out pc.pc
```

## Stack
Java, multithreading, synchronization
