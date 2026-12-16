# Computers

## Basics

Inst

### Parts

Main parts:

- CPU: Where instructions are executed
- MMU: Manages memory access between CPU and RAM
- RAM: Where instructions and data for CPU lives
- MOBO:

<img src="./images/mmu.png" width="200" height="200"/>

Controllers (circuit that controls):

- Fan controller
- Memory controller
- USB controller (in motherboard)
- Audio controller

Adapters (device you plug in)

- Graphics adapter (graphics card)
- Network adapter (NIC)
- Bluetooth adapter
- M.2 PCIe for SSD

### Flow of bits

1. Type "hello"
2. shell reads each letter in register and stores in memory
3. press enter shell loads "hello.exe" to main memory with direct memory access (DMA)
4. processor starts executing hello program
5. hello program instructions send string "hello, world" to screen
   <br>
   <img src="./images/intel-arch.png" width="200" height="200"/>

### caching

Because processors are faster than memory access and larger memory is slower computers use memory hierarchy<br>
Inside CPU are registers and L1-L3 caches <br>
<img src="./images/cache.png" width="500" height="200"/>

### Operating systems

1. protects hardware
2. provides applicatios interface to computer

Terms:

- Concurrency = t1: task1, t2: task2, t3: task1
- Parallel = t1: task1 + task2, t2: task1 + task2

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
