# Linux Kernel Block IO Optimization

## 1) Introduction

As software engineers, we often focus on algorithms, time complexity, and CPU-side optimizations when trying to make our programs faster. However, at the lower level of the software stack, performance is often heavily affected by something much slower than the CPU: **Block I/O**.

No matter how efficient our code is, an application cannot continue processing data that has not arrived yet. If the required data must be fetched from storage, the CPU may simply end up waiting. In many real-world systems, this waiting time can dominate the overall execution time.

As a system software developer, I used to think of storage mostly as a place where files are saved and loaded. However, while studying Linux storage performance, I realized that storage access is not just a simple read/write operation. It involves the filesystem, page cache, block layer, I/O scheduler, device driver, and finally the storage device itself.

In this post, I want to organize what I have learned about **why Block I/O optimization is necessary**, starting from the fundamental performance gap between CPU, memory, and storage.

## 2) Why Is Block I/O Optimization Necessary?

The simplest answer is this:

> *Storage is one of the slowest components in a computer system.*

Modern CPUs can execute instructions extremely fast. They operate at GHz-level clock speeds, and many operations can be completed within just a few CPU cycles. However, storage devices operate on a completely different time scale.

To understand why this matters, let’s first look at the memory hierarchy.

Memory Hierarchy (Source: https://spear-itn.eu/memory-hierarchy-how-does-computer-memory-work/ )

In this hierarchy, the upper layers are faster, smaller, and more expensive. The lower layers are slower, larger, and cheaper.

Storage is located at the very bottom of this hierarchy. It provides large capacity, but it also has the highest access latency. In general, storage access is known to be significantly slower than DRAM access. Even modern SSDs are usually hundreds to thousands of times slower than DRAM in terms of access latency, and HDDs can be tens of thousands of times slower.

The exact latency depends on the hardware, workload, and access pattern, but the important point is the order of magnitude. CPU caches and DRAM operate at nanosecond-level latency, while storage devices operate at microsecond- or millisecond-level latency.

This means that storage access is not just “a little slower” than memory access. It belongs to a completely different latency scale.

Even if the CPU is fast enough to process data immediately, it cannot do anything useful if the required data is still being fetched from storage. In that case, the system is not limited by computation speed. It is limited by how quickly data can be delivered to the CPU andthis is where Block I/O optimization becomes important.

> Block I/O optimization is about making the system access storage **less often, more predictably, and more efficiently**.

## 3) Understanding the Linux Block I/O Stack

As we discussed earlier, storage access can become a major bottleneck in a system. Then, when an application reads or writes a file, through which path does the I/O request actually travel before it reaches the storage device?

In Linux, Block I/O is not as simple as sending a request directly to the disk whenever an application calls `read()` or `write()`. Between the application and the actual storage device, there are multiple layers such as VFS, Filesystem, Page Cache, Block Layer, I/O Scheduler, and Device Driver.

A simplified view of the overall flow looks like this:

Linux Block I/O Stack (Source: ChatGPT Image)

### 3.1 Application

An application accesses files through interfaces such as `read()`, `write()`, `pread()`, and `mmap()`.

At this layer, information such as file name, file descriptor, offset, and size matters. The application does not know where the actual data is stored on the storage device.

From the application’s point of view, data exists in the form of files. An application simply requests a certain number of bytes from a specific offset in a file.

For example, we can think of a request like this:

```c
Read 4096 bytes from offset 0 of file A
```

At this point, the application does not know which sector of the storage device contains that data. What the application sees is a logical file object and a continuous byte offset inside that file.

### 3.2 Virtual File System (VFS)

VFS stands for ***Virtual File System***. It is an abstraction layer that allows Linux to handle different filesystems through a common interface.

Linux can use many filesystems such as ext4, XFS, and Btrfs. However, applications can access all of them using the same system calls, such as `open()`, `read()`, and `write()`.

VFS provides this common interface and forwards file operations to the actual filesystem implementation.

### 3.3 Filesystem

The Filesystem translates logical file offsets into actual block locations on the storage device.

When an application requests “4KB from offset 0 of file A,” the Filesystem has to find out which physical blocks contain that file range. This process uses metadata such as inodes, extents, and block mapping information.

One of the key roles of the Filesystem can be summarized as follows:

```c
File offset
    |
    v
Filesystem mapping
    |
    v
Device block / sector
```

Therefore, even if a file appears continuous from the application’s point of view, it may not be physically continuous on the block device.

### 3.4 Page Cache

The Page Cache is a memory area that caches file data read from storage.

When an application requests file data, the kernel first checks whether the requested data already exists in the Page Cache. If it does, the kernel can return the data directly from memory without accessing the storage device.

In this case, no actual Block I/O occurs.

If the requested data is not in the Page Cache, the kernel reads it from the storage device, stores it in the Page Cache, and then returns it to the application.

Therefore, the Page Cache plays a very important role in Linux I/O performance. In many cases, repeated file access is served from the Page Cache rather than the storage device.

(This is where *‘Readahead’* comes into play. I will explain it later in this post.)

Page Cache Hit vs Miss (Source: ChatGPT Image)

### 3.5 Block Layer

The Block Layer manages I/O requests from the Filesystem in a form that block devices can process.

At this stage, the important information is no longer the file offset. Instead, the request is described in terms of device sector, size, and I/O direction such as read or write.

The Block Layer queues I/O requests, merges adjacent requests, and groups them into request structures. Through this process, multiple small I/O operations can be merged into a larger I/O operation.

Merge Request in the Block Layer (Source: ChatGPT Image)

### 3.6 I/O Scheduler

The I/O Scheduler determines the order in which requests in the Block Layer are processed.

When multiple I/O requests arrive at the same time, processing them strictly in arrival order is not always optimal. Handling nearby block requests together can increase sequential access, and latency-sensitive requests may need to be prioritized.

Linux provides I/O schedulers such as `mq-deadline`, `bfq`, and `none`. The best scheduler depends on the storage device type and workload characteristics.

### 3.7 Storage Device

Finally, the actual Storage Device processes the request.

The storage device may be an SSD, HDD, NVMe device, eMMC, UFS, or another type of storage. Inside the device, the actual data access depends on the device architecture, such as the controller, cache, flash translation layer, NAND flash, or magnetic platter.

## 4) Common Block I/O Optimization Techniques

In the previous section, we looked at the overall flow of the Linux Block I/O stack. Now, let’s summarize some common techniques that can be used to improve Block I/O performance.

The core idea of Block I/O optimization is not simply to “make the disk faster.” More precisely, it is about reducing the cost of storage access in several ways.

```c
1. Reduce unnecessary I/O.
2. Convert small I/O requests into larger ones.
3. Make random access patterns closer to sequential access patterns.
4. Read required data in advance.
5. Overlap I/O waiting time with other work.
6. Balance the trade-off between I/O cost and CPU cost.
```

From this perspective, let’s look at several representative Block I/O optimization techniques.

### 4.1 Creating Sequential Access Patterns

One of the most fundamental I/O optimization techniques is to reduce random access and create a more sequential access pattern.

In general, storage devices handle continuous reads more efficiently than multiple scattered reads.

This difference is especially significant on HDDs. Since HDDs use physical platters and mechanical heads, accessing data from different locations requires head movement. This head movement introduces seek time. As random I/O increases, seek overhead also increases, which leads to higher overall I/O latency.

On the other hand, if data is laid out continuously and accessed sequentially, the amount of head movement can be reduced. This is why sequential access is very effective on HDDs.

```c
Random access
sector 100 → sector 5000 → sector 300 → sector 9000

Sequential access
sector 100 → sector 101 → sector 102 → sector 103
```

For SSDs, the situation is slightly different. Unlike HDDs, SSDs do not have mechanical head movement, so seek time is almost negligible. Because of this, it may seem like sequential access is not very important for SSDs.

However, sequential access patterns still matter even on SSDs.

**The first reason** is request merging in the Linux Block Layer. If multiple small I/O requests target adjacent sectors, the Block Layer can merge them into a single larger request. This reduces the number of requests and lowers per-request overhead.

**The second reason** is that SSD controllers may handle adjacent data access more efficiently. Internally, SSDs use NAND flash, channels, dies, planes, controller caches, and other structures. Therefore, compared to many small and scattered requests, larger requests over adjacent regions may allow the SSD controller to process I/O more efficiently.

### 4.2 Using Readahead

*Readahead* is a technique that reads data into the Page Cache before the application explicitly requests it.

This technique is based on spatial locality. Spatial locality means that when a certain data location is accessed, nearby data is likely to be accessed soon as well.

For example, suppose an application is reading a file sequentially.

```c
read offset 0KB
read offset 4KB
read offset 8KB
read offset 12KB
```

When the kernel observes this kind of access pattern, it can predict that the following offsets will probably be needed soon. So, before the application requests them, the kernel reads the next part of the file into the Page Cache.

As a result, when the application later requests that data, it may already exist in the Page Cache. In that case, the kernel does not need to access the storage device, and no actual Block I/O occurs. This reduces I/O latency.

```c
Without readahead
Application request → Storage access → Wait → Return data

With readahead
Kernel preloads data → Application request → Page Cache hit → Return data
```

The key point of *readahead* is not that it eliminates storage latency. Instead, it pays that latency earlier, before the application actually waits for the data.

### 4.3 Using a Prefetcher

If *readahead* is a kernel-driven mechanism that automatically reads data based on observed access patterns, a *prefetcher* is a more explicit way to read required data in advance.

The idea is simple.

## Get Kim Tae Hyun’s stories in your inbox

Join Medium for free to get updates from this writer.

If we know which data the Main Process will use later, a separate *Prefetcher* can read that data first and load it into the Page Cache. Then, when the Main Process actually needs the data, it can retrieve it directly from the Page Cache without waiting for storage I/O.

```c
Without prefetcher
Main Process → read data → wait for I/O → continue

With prefetcher
Prefetcher → read data into Page Cache
Main Process → Page Cache hit → continue
```

This approach can be used for application startup, boot-time optimization, and large-scale data processing.

One representative example was Android’s IORap, although it has now been deprecated. IORap tried to reduce app startup time by learning the file access pattern during application launch and preloading the required data on later launches.

### 4.4 Choosing an Appropriate I/O Scheduler

The I/O Scheduler determines the order in which requests in the Block Layer are processed.

When multiple I/O requests arrive at the same time, simply processing them in arrival order is not always optimal. In some cases, it may be more efficient to process requests for nearby sectors together. In other cases, latency-sensitive requests may need to be prioritized.

Linux provides several I/O schedulers, and each scheduler has different behavior.

Some schedulers focus on reducing latency. Some focus on fairness. Others aim to pass requests to the device with minimal reordering and overhead.

Representative Linux I/O schedulers include:

```c
mq-deadline
bfq
none
kyber
```

However, there is no single scheduler that is always the best choice. The appropriate scheduler depends on the characteristics of the storage device, such as HDD, SATA SSD, NVMe SSD, eMMC, or UFS. It also depends on the workload, such as whether it is sequential or random, read-heavy or write-heavy.

Therefore, I/O Scheduler optimization is not just about changing the scheduler. It requires understanding both the workload and the storage device.

I will cover the detailed behavior of I/O schedulers in a separate post.

### 4.5 Using Asynchronous I/O

In normal synchronous I/O, a process submits an I/O request and then blocks until the data is ready.

```c
read()
  |
  v
wait for I/O
  |
  v
continue
```

This model is simple, but if storage latency is high, the process may spend a long time doing nothing while waiting for I/O to complete.

Asynchronous I/O is a technique for reducing this problem. Instead of blocking immediately after submitting an I/O request, the process can continue doing other work and handle the completion event later.

```c
submit I/O
  |
  v
do other work
  |
  v
handle completion
```

This does not remove I/O latency itself. However, it allows the program to overlap I/O waiting time with computation or other tasks. In other words, it helps hide latency.

A representative asynchronous I/O interface in Linux is `io_uring`. `io_uring` uses a submission queue and a completion queue to reduce system call overhead and efficiently submit and complete many I/O requests.

However, using asynchronous I/O does not automatically make every program faster. The program must be designed so that it can do useful work while I/O is in progress. Therefore, asynchronous I/O is not just an API change. It is an optimization related to the program’s execution model itself.

### 4.6 Creating Compressed File or Filesystem Images

Another possible optimization is to reduce the amount of I/O by storing files or filesystem images in a compressed form.

This technique uses the trade-off between CPU performance and I/O performance.

If a system has low CPU usage but high I/O wait time and high storage utilization, the bottleneck is likely storage I/O rather than CPU. In this case, storing data in compressed form and decompressing it with the CPU during reads can be beneficial.

```c
Without compression
Read 100 MB from storage

With compression
Read 40 MB from storage
Decompress to 100 MB in memory
```

With compression, the amount of data that must be read from storage is reduced. Therefore, if I/O throughput is the bottleneck, the total time may decrease.

Of course, this is not free. Compressed data must be decompressed after it is read, which adds CPU cost. If the CPU is already busy, compression may actually make performance worse.

Compression-based optimization can be useful when the following conditions are true:

```c
The CPU has spare capacity
I/O wait is high
Storage throughput is limited
The amount of read data is large
The I/O reduction is greater than the decompression cost
```

## 5) Things to Be Careful About When Optimizing Block I/O

In the previous section, we looked at several common Block I/O optimization techniques, such as creating sequential access patterns, using *readahead*, using a *prefetcher*, choosing an I/O scheduler, using asynchronous I/O, and applying compression.

However, an important point is that these techniques do not always lead to better performance. The result of Block I/O optimization can vary significantly depending on the workload, memory state, filesystem layout, and storage device characteristics.

Therefore, when applying these optimizations, we need to be careful about the following points.

### 5.1 Unnecessary Readahead Can Hurt Performance

*Readahead* is a technique that loads data into the Page Cache before it is actually requested by the application. It can be very effective for workloads that read files sequentially.

However, if the *readahead* size is too large, or if the prefetched data does not match the actual access pattern, it can become a problem.

For example, suppose an application only reads the beginning of a file, but the kernel reads a much larger region into the Page Cache in advance.

```c
Application actually uses:
[ A ][ B ]

Readahead loads:
[ A ][ B ][ C ][ D ][ E ][ F ][ G ]
```

In this case, `C`, `D`, `E`, `F`, and `G` may never be used. As a result, unnecessary I/O occurs, and Page Cache space is wasted.

This can be especially harmful when the system does not have enough free memory. If unnecessary data occupies too much Page Cache space, other useful cache pages may be evicted. In that case, readahead does not improve performance. Instead, it causes cache pollution.

Therefore, increasing the *readahead* size is not always the right answer. We should first profile which file ranges and offsets are actually accessed by the workload, and then tune the *readahead* policy or size based on that access pattern.

In other words, the key point of *readahead* is not “read more data in advance,” but “read the right amount of data that will be used soon.”

### 5.2 Readahead Usually Works Based on File Access Patterns

Another point to be careful about is that *readahead* does not simply work based on physical adjacency on the storage device.

Applications read data in units of files. Therefore, in the normal file read path, *readahead* is usually based on the offset progression within a file.

For example, suppose File A and File B are physically placed next to each other on the storage device.

```c
Physical layout on storage:
[ File A blocks ][ File B blocks ]
```

Even if the application reads File B right after reading File A, we should not expect File A’s *readahead* to automatically continue into File B.

*Readahead* is closer to predicting that “the next offset of this same file will likely be read soon.”

```c
File A:
offset 0KB → 4KB → 8KB → 12KB
          readahead can predict next offsets in File A
```

However, the following case is different.

```c
File A read ends
File B read starts
```

Even if File A and File B are physically adjacent, *readahead* generally predicts the next region within File A. It does not automatically cross the file boundary and continue reading File B.

However, if I/O requests for File A and File B reach the Block Layer, target adjacent sectors on the same device, and satisfy the merge conditions, they may still be merged at the Block Layer.

In short:

```c
Readahead:
Prefetches upcoming data based on file offsets

Request merge:
Combines adjacent sector requests in the Block Layer
```

Therefore, physically placing files next to each other does not directly extend *readahead* across files. Instead, it should be understood as a way to increase the chance that adjacent sector requests can be merged in the Block Layer.

### 5.3 Prefetcher Timing Is Critical

A *prefetcher* reads data in advance and loads it into the Page Cache before the Main Process needs it. If it works well, the Main Process can hit the Page Cache when it actually accesses the data, reducing I/O wait time.

However, for a *prefetcher*, “when to prefetch” is just as important as “what to prefetch.”

If prefetching happens too early, the following problem can occur.

```c
Prefetch too early
    |
    v
Data loaded into Page Cache
    |
    v
Other memory activity happens
    |
    v
Prefetched data gets evicted
    |
    v
Main Process reads data
    |
    v
Cache miss
```

In this case, even though the *prefetcher* read the data in advance, the data may be evicted from the Page Cache before the Main Process actually uses it. Then the Main Process still has to perform storage I/O, and the benefit of prefetching disappears.

On the other hand, prefetching too late is also ineffective.

```c
Prefetch too late
    |
    v
Main Process already waits for I/O
```

If the Main Process has already requested the data and is already waiting for I/O, a late *prefetcher* cannot meaningfully improve performance.

Therefore, when using a *prefetcher*, we need to choose an appropriate prefetch window based on when the Main Process will access the data.

The ideal timing looks like this:

```c
Prefetch starts early enough
    |
    v
Data is loaded into Page Cache
    |
    v
Main Process reaches that data
    |
    v
Page Cache hit
```

In other words, prefetching should be neither too early nor too late. Ideally, the data should be ready in the Page Cache shortly before the Main Process needs it.

To achieve this, we need to profile which files are accessed during execution, when they are accessed, and how long prefetching takes.

## 6) Summary

Block I/O optimization is not just about making the storage device faster. In most cases, we cannot change the physical characteristics of the device itself. Instead, what we can optimize is how the system accesses storage.

In this post, we first looked at why storage access can become a major bottleneck. Compared to CPU caches and DRAM, storage devices operate on a much slower latency scale. Therefore, even if the CPU is fast, the entire system can still become slow if the required data does not arrive from storage quickly enough.

Then, we briefly explored the Linux Block I/O stack. A simple file read request from an application does not go directly to the disk. It passes through multiple layers such as VFS, Filesystem, Page Cache, Block Layer, I/O Scheduler, Device Driver, and finally the storage device. Each layer can affect I/O performance in a different way.

We also discussed several common Block I/O optimization techniques:

```c
1. Creating sequential access patterns
2. Using readahead
3. Using a prefetcher
4. Choosing an appropriate I/O scheduler
5. Using asynchronous I/O
6. Using compression to reduce I/O size
```

Each technique reduces storage access cost from a different angle. Sequential access can reduce random I/O overhead. Readahead and prefetching can reduce application-visible I/O wait time by loading data into the Page Cache in advance. I/O schedulers can change how requests are ordered. Asynchronous I/O can overlap I/O waiting time with other work. Compression can trade CPU cycles for reduced storage reads.

However, none of these techniques is always beneficial.

Large readahead can cause unnecessary I/O and Page Cache pollution. Readahead usually works based on file offset patterns, not simply physical adjacency between different files. Prefetching can lose its benefit if it happens too early or too late. Compression can hurt performance if the CPU is already the bottleneck.

Therefore, the most important rule in Block I/O optimization is simple:

> *Do not optimize based on guesswork. Optimize based on profiling.*

Before applying any optimization, we should first understand the workload, measure the actual I/O pattern, identify where the bottleneck occurs, and then choose the proper optimization technique.

In the end, good Block I/O optimization is not about applying every possible trick. It is about understanding where the system is waiting, why it is waiting, and how to reduce that waiting time in the most appropriate way.
