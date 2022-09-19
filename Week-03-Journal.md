**An Introduction to Memory**

In computers, an operating system (OS) is an integral program that manages every other program in a computer system. The OS has three primary goals: to be a resource allocator, a program scheduler, and a program mediator. However, in order to carry out these processes, the OS is required to manage a resource that is just as integral as itself: memory. Memory is one of the most critical components of a computer, so becoming proficient and knowledgeable about its operation is important for any computer scientist. When the OS is capable of managing memory, it can track used and free memory while also providing memory for new processes. Both the OS and memory are ultimately fundamental building blocks that when used together can accomplish a great deal.


**An Overview of Memory**

There exists two main types of memory: random-access memory (RAM) and read-only memory (ROM).

RAM is a chargeable memory bank found on adapters and motherboards that holds running applications and stores a portion of the running OS. Because it is volatile, removing power from the computer where it is implemented can potentially wipe data, so although it can retrieve data quickly this feature can become meaningless if data is lost for such reasons.

RAM is divided into two major types: dynamic RAM (DRAM) and static RAM (SRAM). DRAM is cheaper but slower than SRAM because it requires periodic refreshes to rewrite the memory chip. On the other hand, SRAM operates at a faster rate and, in addition to holding the most frequently used data, can hold data so the CPU does not convert back to the slower DRAM chips. CPUs should not have to wait to receive instructions, which stipulates why SRAM is the preferable option.

By comparison, ROM is a non-chargeable memory bank that is also found on adapters and occasionally motherboards, however it has the advantage of being non-volatile—meaning data will stay in the system even when power is removed from the computer.

Ultimately, every part of a computer including RAM, hard drive space, and video memory must work in conjunction with each other in order to provide good and optimal system performance.


**Memory Module Types**

As a result of the drawbacks of DRAM, more efficient DRAM technology has been produced but also increased pricing to a noticeable extent. The following list shows the new types of DRAM that have been produced and what they brought to the operation forefront:

1. Synchronous DRAM (SDRAM) supplies very fast burst memory access and synchronizes its operation with the CPU clock signal to elevate the former. It also incorporates new memory addresses before retrieval of data in the old address is complete.
2. Double Data Rate RAM (DDR) is developed from SDRAM technology and can send twice as much data as older models. It can also transmit data on both sides of the clock signal.
3. Double Data Rate 2 RAM (DDR2) operates like DDR but uses 240-pin DIMMs. It is also not compatible with DDR.
4. Double Data Rate 3 RAM (DDR3) is an upgrade from DDR2 that uses an 8-bit prefetch buffer compared to DDR2’s 4-bit prefetch buffer. It is incompatible with both DDR and DDR2 since it supports multi-core processor-based systems.
5. DDR3L is a DDR3 module that runs at a lower voltage of 1.35 volts but in turn has less heat and power consumption.
6. Double Data Rate 4 RAM (DDR4) operates at a lower voltage but has faster speeds and can store up to 512 gigabytes of memory on a single module.
7. DDR4L uses a lower voltage of 1.05 volts compared to a DDR4 module but functions largely the same.
8. Rambus DRAM (RDRAM) is packaged in 184-pin RIMMs and requires installation in pairs with dual- and quad-channel motherboards. Even if certain memory slots are not needed—a result of memory banks being tied together—each slot must be filled when RIMMs are used.

As mentioned in the last journal, chipsets will be vital in determining whether or not a motherboard can support faster memory chips, so having a solid idea about how each of these types of RAM operate is important.


**Memory Features**

In order to plan the memory installation process accordingly, the features on a memory chip must also be determined. The following list shows features that are commonly on a memory chip and their intended use:

1. Parity is a technique that checks for the accuracy of data in the system.
2. Non-parity is a chip that does not check any data errors in the system but rather simply helps to manage the memory.
3. An error correcting code (ECC) is an alternative method to parity that uses a mathematical algorithm to verify data accuracy. It can detect, at best, 4-bit memory errors and correct 1-bit memory errors.
4. Unbuffered memory is the opposite of registered memory and is faster than registered or fully buffered memory. It has access to the memory controller.
5. Buffered memory (or registered memory) has extra chips near the bottom of its chip that delay all data transfers by one clock tick. This is done to also ensure data accuracy.
6. Serial presence detect (SPD) has an extra EEPROM that holds information about the DIMM (most notably capacity, refresh rates, and voltage). The data is then read and used by the BIOS/UEFI for best performance.
7. Single-sided memory is a memory module that supplies one bank of memory and transfers 64 bits to the CPU.
8. Double-sided memory is a single-sided memory module developed to contain two memory modules in one container (two banks) and sends data to the CPU 64 bits at a time. In turn, more banks of memory become available on the motherboard without requiring additional memory slots.
9. Dual-voltage memory operates at a lower voltage level than other memory types but has less heat. If the motherboard supports this, then it can be utilized.
10. Extreme memory profile (XMP) enables the BIOS to configure voltage and timing settings to overclock the memory effectively.

Memory will ultimately be key for a number of goals, including relocation (where programs are located in memory), protection (keeping programs from interfering with each other), sharing (allowing programs to share information with each other if needed), contiguous organization (ensuring programs are mapped correctly based on available space), and non-contiguous organization (ensuring memory is organized appropriately based on need versus available space).


**Memory Management**

To help manage the goals of memory, the OS performs partitioning, paging, and segmentation.

The OS can implement two forms of partitioning: fixed partitioning and variable partitioning. Fixed partitioning involves splitting memory into partitions so they may be assigned in a particular way. Fixed partitioning is ultimately an easier implementation process since memory will remain unchanged even after creation. On the other hand, variable partitioning involves partitioning memory based on program size, allowing for less wasted space and program restriction. What the two types of memory boil down to is ease versus performance.

Paging involves breaking down physical memory into equal-sized pages. Paging allows memory to be assigned an available page frame on a page table and refer to it for effective use. In turn, the OS is able to locate the data on the page table, obtain an empty page frame in RAM to store said data, load said data into the empty page frame, update the page table to show the new data, and finally return control to the program to retry the instruction that caused the page fault.

Lastly is segmentation, which involves breaking down memory spaces into logical segments like code, data, or stack—all of which can be created for any program executing on 80186 and higher microprocessors. By separating the segments, memory security is increased and specific requests can be made. These requests may include what the program desires to do, the segment that the program desires to operate on, or having an offset designate an exact memory location to modify in the system.

One other important element is virtual memory, which is a computer system technique that gives an application program the impression that it contains contiguous working memory (which may otherwise be fragmented or overflowed onto disk storage). Both the OS and CPU share the responsibility of managing virtual memory, allowing large applications to be programmed easier and use RAM more efficiently.


**Windows Disk Caching**

Disk caches are a fundamental part of Windows computers, allowing any storage drives to be stored. In addition, virtual memory uses hard drive space as if it were RAM so the OS can run larger applications and manage multiple applications loaded simultaneously. If the system pages frequently and constantly passes data back and forth from RAM to the hard drive, the cache size will automatically shrink to better manage the stored memory.

Many applications will use a block of hard drive space called a swap file (or page file or paging file) to exchange memory away from RAM and ultimately extend the amount of available memory.

Usually, 32-bit Windows systems are limited to 4 gigabytes of physical memory that is separated into two 2-gigabyte sections. Some motherboards do support a feature called physical address extension (PAE), however such a feature is only relevant when these operating systems are being used. The same case applies to 64-bit Windows systems, but their virtual memory is not split evenly between shared system memory and an application. Instead, the application is limited to 8 terabytes of the 16-exabyte theoretical maximum. Still, a lot goes into handling memory.

For optimal performance, any Windows operating system should place as much free hard drive space to the side as possible for sufficient virtual memory and caching.


**Monitoring Memory Usage Under Windows Systems**

Windows systems incorporate a performance utility containing graphs that visually demonstrate the CPU and memory usage of the device. The following is a list of terms that indicates several roles in monitoring memory:

* Total Physical Memory indicates the amount of RAM installed.
* Cached Physical Memory indicates the pages of memory that can be written to disk form.
* Available Physical Memory indicates the amount of physical and paged memory that is available for application use.
* Free Physical Memory indicates the amount of available physical RAM memory.
* Paged Kernel Memory indicates what applications can be copied to the paging file and thus free up RAM memory.
* Non-Paged Kernel Memory indicates any memory bound to the RAM that is available exclusively to the OS.
* Up Time indicates how long the system has been up and running.
* Commit is a snapshot of virtual memory requests that, if exceeds the total physical memory, will likely indicate that the system is paging to the hard drive too much.
* Handles indicate the number of resources that the OS is currently dealing with.
* Threads indicate the number of objects contained within running processes that execute program instructions.
* Processes are executable programs that are currently running, like Notepad.

Processes, in particular, are very important and handled by the CPU. They require processor time, memory, I/O devices, and files during startup, while the OS provides necessary resources and controls the process progress. The OS also maintains a process table or process control block (PCB) to keep track of the state of each of the processes. A process can be placed into one of five states: executing (implies that it is running and has control of a CPU), waiting (implies that it is ready to run but must wait for a CPU to jumpstart it), blocked (implies that it is waiting on an I/O device), suspended (implies that it can run but the OS chooses not to run it), or ready (implies that it can run but has not been allocated CPU time). No matter the state, the end result of processes—what they schedule—will involve maximizing throughput, minimizing overhead, balancing resource use between utilization and resource time, enforcing priorities, avoiding indefinite postponement, giving preferences to processes holding key resources, degrading gracefully under stress, and being all-around predictable.

In addition, memory processes are represented by the following terms:

* “In use” indicates memory currently being used.
* “Modified” indicates memory that is holding data needed to be written to the drive before that memory location can be used by something else.
* “Standby” indicates memory that is cached and currently on standby.
* “Free” indicates memory that is available to be used.
* “Available” indicates physical memory that is available for application/OS use.
* “Committed” is expressed using two numbers, the first of which indicates how much memory the OS has identified that needs memory and the second of which indicates how much physical and virtual memory is available.
* “Cached” indicates a memory space with data needed to be written to disk before becoming available. It also indicates cached data that is currently not being used.
* “Paged pool” indicates memory set aside for OS functions or device drivers that can be written to disk if necessary.
* “Non-paged pool” indicates memory set aside for OS functions where device drivers must remain in physical memory and not be paged out.
* “Speed” indicates the speed of the RAM chips.
* “Slots used” indicates the memory slots used for memory modules; indicates the total number of memory slots.
* “Form factor” indicates the type of memory module used in laptops like DIMM.
* “Hardware reserved” indicates memory that is reserved for device drivers or firmware and can not be used by Windows for any other purpose.


**Flash Memory**

Flash memory is a type of nonvolatile, solid-state memory that holds data even when the computer is turned off. It acts as a replacement for the BIOS chip and stores the OS and its instructions. Flash memory is used for a variety of things. Some tablets use flash memory for basic storage, digital cameras use it for picture storage, scanners use it for image storage, and printers use it for font storage. How flash memory is used will always vary by device.

USB flash drives are very popular and allow storage of up to 256 gigabytes (higher capacities are apparent as well). Generally-speaking, the Windows operating system can recognize flash drives and assign a driver letter that allows the file explorer to copy files from the device to the drive. Although flash drives are fairly inexpensive and simple to use, they require a patient mind and need to be used carefully. For instance, when disconnecting a flash drive, it is important to not remove it until your device prompts you to do so. Otherwise you could risk data corruption or damaging your device.

Just like flash drives, memory is a component that needs to be handled carefully in order to operate appropriately and effectively.


**Guiding Questions**

I have a total of 8 gigabytes installed on my laptop with 7.77 gigabytes that are currently usable, and the only applications I typically use are Microsoft Edge, streaming services, Google Drive, Word, and any school-related resources. Sometimes I play a few games on my laptop, however they only require around a few gigabytes of memory. So, with that in mind, I think my laptop should have a smaller page file since I do not need much more space on top of what I already have. I could certainly benefit from a little more space, but definitely not a large amount since I do not have any other applications at the moment that require such extra space.

Last month, I was playing a game on my laptop with my future college freshman roommates and it lagged heavily and had a tremendous amount of slowdown. The game did not have the biggest memory size but it was still slowing down my computer tremendously. To remedy this issue, I closed out a number of other applications like Microsoft Edge and Google Drive since I tend to leave those open a lot even when I am not using them. With the game being the only application that was now running on my screen, it started to run smoother and I noticed less slowdown. It may sound simple, but even methods like this can help boost your computer performance. Any time I have run into an issue like this, I usually start by closing other open applications. And it, for sure, has made a difference.