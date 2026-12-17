# Virtualization

## Process virtualization

### Process

- OS creates process by loading static code data from disk into memory
- OS can run multiple processes by time sharing
- time sharing means OS switches processes concurrently via context switch
- Time sharing creates virtualization/illusion of the CPU
- Scheduling policy decides which program to run
- Part of process isb address space, it's memory

### Process API

Calls programs can make related to processes

```mermaid
graph TD;
    A[Process API];
    A --> B[Create new];
    A --> C[Destroy];
    A --> D[Wait];
    A --> E[Suspend/resume etc.];
    A --> F[Status];
```

### Process creation

Static program to running process

```mermaid
graph TD;
    A[Process creation];
    A --> B["Load executable static data into address space lazily (earlier eagerly)"];
    B --> C["Create run time stack and allocate it with main args"];
    C --> D["Create heap and adjust it dynamically"];
    D --> E["Create file descriptors for I/O"];
    E --> F["Start execute main"];
```

### Process states

```mermaid
graph TD;
    Running((Running));
    Ready((Ready));
    Blocked((Blocked));

    Running -->|Descheduled| Ready;
    Running --> Zombie;
    Zombie --> Kill;
    Ready -->|Scheduled| Running;
    Running -->|I/O: initiate| Blocked;
    Blocked -->|I/O: done| Ready;
```
