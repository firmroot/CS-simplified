# Systems

## Architecture

**Parts:**

- **CPU:** Where instructions are executed

- **MMU:** Manages memory access between CPU and RAM

- **RAM:** Where instructions and data for CPU lives

- **MOBO:** Connects all the pieces

<img src="./images/mmu.png" width="200" height="200"/>

**Controllers:**

- Fan controller (in motherboard)

- Memory controller (in motherboard)

- USB controller (in motherboard)

- Audio controller (in motherboard)

- Network controller (in motherboard)

- PCIe controller (in motherboard)

**Adapters:**

- Graphics adapter (GPU, connects to PCIe)

- Network adapter (NIC, connects to PCIe)

- Bluetooth adapter

- Sound adapter (PCIe, better audio)

### Program flow

1. Type _hello_: shell reads through registers into memory.

2. Press enter: shell loads _hello.exe_ to main memory with direct memory access (DMA).

3. Processor starts executing hello _hello.exe_.

4. Hello program instructions _printf_ instructs cpu to output "hello, world" to graphics adapter.

   <img src="./images/intel-arch.png" width="300" height="200"/>

### Caches

Caching is good because processors are faster than memory and would have to wait data.

Access to larger memory is slow.

CPU chip typically contains regiter file and L1-L3 caches.

<img src="./images/cache.png" width="500" height="200"/>

### Operating systems

1. Protects hardware from misuse.

2. Provides applications an interface to hardware.

<img src="./images/os.png" width="400" height="200"/><br>

Abstractions:

1. Process
   - Abstracts processor, main memory (via virtual memory), I/O devices (via files)
   - Context switch = concurrently run processes via switching and saving context
   - Thread = control flow of task
2. Virtual memory
   - Abstracts main memory
   - Virtual address space:
     - program code and data (address: 0x0)
     - heap (grows up)
     - libraries
     - stack (grows down)
     - kernel
3. File
   - Abstracts I/O devices

### Networks

Systems communicate with each other via network adapter. Global network is special case called the Internet. Internet provides applications such as WWW and email.

### Concurrency and parallelism

- Concurrency = t1: task1, t2: task2, t3: task1
- Parallel = t1: task1 + task2, t2: task1 + task2

Examples of parallelism:

1. thread level concurrency
   - with multicore or hyperthreaded cpu is possible to execute many control flows in parallel
2. Instruction-Level paralellism
   - many even 100 instructions at the same time (clock cycle)
3. SIMD (single instruction, multiple data) parallelism
   - special hardware allows add for example 8 pairs of floats in parallel
   - vector data type

## Data and data manipulation

Computers process bits, 0 or 1

```c
// char = one byte or 8 bits
char zero = 0;
printf("%b\n", zero); //0b00000000
printf("%x\n", zero); //0x00

char maxbyte = 255;
printf("%b\n", maxbyte); //0b11111111
printf("%x\n", maxbyte); //0xFF
```

There are two different file types: text files and binary. Text files is encoded using ASCII and other encodings, whereas binary file contain data that for computer.
In the end all files are binary. There are programs to that convert text files into binary via assembly.

Interpretation:

- Unsigned
- Signed
- Floating point

Overflow:

```c
#include <limits.h>
#include <float.h>
#include <stdio.h>


// unsigned overflow
unsigned umax = UINT_MAX; // UINT_MAX
umax += 1; // 0 (no need to define UINT_MIN in limits.h)
printf("%u", 0u - 1); // UINT_MAX

// signed overflow
int imax = INT_MAX;
int imin = INT_MIN;
++imax; // imin
--imin; // imax


// float overflow
float fmax = FLT_MAX;
float fmin = FLT_MIN;
++fmax; // inf
--fmax; // -inf
```
