**An Overview of Secondary Storage**

As established, the main purpose of a computer system is to execute programs in conjunction with the data that is supplied. Although both components are easily accessible, their execution depends on where they are located—specifically main memory. Although main memory is generally too small to store every program and bit of data permanently, both must reside in main memory whenever they are executed because leaving both in main memory risks corruption upon turning off the power. For reasons such as these, we have secondary storage that can take on many forms. One of the most common examples of secondary storage is a hard drive, which has a widespread amount of capabilities.


**An Overview of Hard Drives and Storage Devices**

The primary purpose of storage devices is to hold numerous forms of data like photos, PDFs, movies, word processing documents, spreadsheets, and far more. Storage devices are especially popular in the Internet and mobile industry, including with companies such as Amazon, Dropbox, Google, Microsoft, and SugarSync Inc. Data in storage devices can also be stored “in the cloud”, meaning that they can access other storage devices through the Internet that are available to store data. Cloud storage encompasses a multitude of servers and devices in remote locations. Companies like Apple, Google, and Microsoft have ultimately made it easy to store or synchronize data with the cloud. But when a more physical approach is preferred, data can also be stored on optical media, flash media, and magnetic media, hard drives in particular being a chief option.

Hard drives are very popular devices for storing data and can be mounted inside of the computer case or attached externally to a specific port like a USB, IEEE 1394 (or FireWare), eSATA, or eSATAp port. They can also be placed inside of an external enclosure, a container for internal storage devices to be attached as external devices. Hard drives are very capable devices that can move data faster than tape drives and store a greater amount of data—a total capacity that extends into the terabytes—than flash drives. However, hard drives are highly sensitive, thus it is important to have a strong understanding of their parts, how to configure and troubleshoot them, and how they work in conjunction with the BIOS/UEFI and the entirety of the operating system.


**Preparing a Hard Drive**

Once a hard drive is correctly installed and configured, it can accept data upon undergoing partitioning and high-level formatting. As the hard drive is partitioned for more efficient use of space, the operating system sets aside a section that represents the minimum for every file. This section is identified as a cluster, which represents the smallest space for a single file to reside on a hard drive. A cluster consists of four or more sectors, subdivisions each made up of 512 bytes that reside on the hard drive track. The number of sectors per track will always vary by the hard drive type.

Although they store a lot of data, a sector on a hard drive has the risk of going bad. When this happens, the entire cluster is relocated to another cluster and the sector is remapped to other sections of the hard drive without extra time or utility. A sector is remapped by the New Technology File System (NTFS), a Windows file system that ensures better cluster management, security, compression, and encryption are at work.

Altogether, the clusters and sectors make up a cylinder, a corresponding track on every surface of the hard drive. In older operating systems, any parts of a cylinder not partitioned were designated as extended partitions, partitions that allow the hard drive to be further divided into logical drives (or volumes) and appear as separate drive letters. The cylinder is also especially important to the partition table, which holds information about the types of partitions created as well as where they reside in the cylinder. Together, the clusters, sectors, and cylinders are able to help regulate data on the hard drive and ensure that it is in working order.


**An Overview of Hard Drive Interfaces**

In order to operate properly, a hard drive must have a set of rules such as what number of heads are on the drive, what commands the drive’s responses, what cables are used with the drive, what devices are supported with the drive, and what number of data bits can be transferred at a time. Such rules ultimately create a standard called an interface, which governs communication processes with the hard drive.

Two of the most major hard drive interfaces are integrated drive electronics (IDEs) and Small Computer System Interfaces (SCSIs), both of which work effectively in connecting external storage devices to such interface systems. Both IDE and SCSI began as parallel (or PATA) architectures—could send multiple bits at a time over multiple paths—and evolved into serial (or SSA) architectures—can send one bit at a time over a single link. Both interfaces also allow multiple devices to attach to the same bus, although this can cause configuration issues as each device has to wait to access the bus individually. Many other interfaces are apparent today, like Apple’s Thunderbolt interface which can attach external storage and display devices. Serial ATA (or SATA) hard drives are also currently being replaced by an interface known as M.2., a connector that allows modules of various sizes to be attached. Such a connector is especially beneficial with mobile devices, laptops, and even solid-state drives.


**An Overview of SSDs**

Besides hard drives, there are also solid-state drives (or SSDs) that are effective storage options. SSDs are internally- or externally-incorporated storage devices that use DRAM or non-volatile flash memory technologies instead of hard drive technologies to eliminate moving parts—the leading cause of hard drive failure. SSDs can also be used in conjunction with mechanical hard drive storage to achieve several other results. Because SSDs typically use flash memory, they produce little heat, are reliable, quiet, secure, long-lasting, and efficient. They also work well in environments where the temperature is extreme and the drive could be jolted.

SSDs are popular in a number of industries including:

* The medical industry, where they are used to store CRT/MRI images as well as monitor equipment and portable devices.
* The IT industry, where they are used to conduct video surveillance, wireless base systems, and security applications.
* The industrial industry, where they are used to test equipment as well as handle robotic systems and manufacturing devices.
* The automotive industry, where they are used to run diagnostics as well as store safety information and travel statistics.

SSDs perform select operations to help manage data including write amplification and wear leveling. Write amplification is an operation that multiplies existing data, however in the process it reduces the device’s lifespan and hinders performance. On the other hand, wear leveling is a technique that involves erasing and writing data using every memory block instead of the same blocks repeatedly. SSDs also operate with single-level memory cells (SLCs) and multi-level memory cells (MLCs) to store data in memory cells. SLCs usually have a longer shelf life and faster transfer speeds than MLCs, however they are more expensive and harder to manufacture.

As useful as SSDs are, they are extremely expensive compared to hard drives and thus draw away a lot of interest. Thankfully, alternatives exist. Hybrid SSDs (SSHDs) have become readily available and include flash memory that provides a combination of mechanical and flash technologies. In addition, flash memory in SSHDs typically contain the most frequently used data sent to the host interface and ultimately provide the best of both worlds with lower costs and a large storage capacity.


**Fault Tolerance**

In the event of hardware or software failure, operating systems have a component called fault tolerance that are able to counteract such failures. When used with a drive array or a redundant array of independent disks, or RAID, fault tolerance can accomplish a great deal in keeping data safe and accessible.

RAID is especially beneficial for using a combination of multiple disks and can be implemented with flash cache modules (FCMs) for effective operation. RAID can also be implemented with a traditional mechanical hard drive since Intel has specific processors and chipsets that support such configurations. Lastly, RAID drives are often “hot-swappable” which means that disks can be pulled in and out of the configuration as needed. Because of this, it is important to refer to the hard drive and computer manuals before hot-swapping any hard drive.

RAID comes in many different levels: RAID 0, RAID 1, RAID 5, RAID 01, and RAID 10. Each of them operates as follows:

* RAID 0 (“striping”) places blocks of data on alternating drives and has the most sufficient read/write performance.
* RAID 1 (“mirroring”) writes data blocks to two different drives and generally performs slower than other levels. However, data here is still recoverable if lost.
* RAID 5 (“striping with parity”) places blocks of data on alternating drives. Parity blocks are also stored here which are calculated by the XOR (“exclusive or”) operation. Generally, RAID 5 is slower than RAID 1 when reading but faster than RAID 1 when writing. It also requires less disk space than RAID 1.
* RAID 01 (0 + 1) mirrors a striped set of disks but has a slight performance hit when writing.
* RAID 10 (1 + 0) stripes a mirrored set of disks but a slight performance hit when writing. However, it provides better fault tolerance than RAID 01. The chance of withstanding failures are ultimately higher in RAID 10 than in RAID 01.

Software RAID is configured through Windows or a separate software provided by the adapter manufacturer. Its capabilities will depend on which way you install it, as you will have control over the RAID as well as resizing and adjusting it if you install the software through Windows. Generic hardware RAID can be installed as follows:

1. Ensure the motherboard ports desired are enabled.
2. Ensure that you have RAID drivers for the hard drives used in the RAID.
3. Manually install and cable the hard drives.
4. Enter the BIOS/UEFI system and enable the RAID.
5. Configure the RAID in the BIOS/UEFI system or by using a special key sequence to enter the configuration.
6. Using the Custom (or Advanced) Installation option, install Windows on the RAID.

Many motherboards now support RAID on top of Windows Vista, 7, 8, and 10 operating systems.


**Disk Performance and Space Management**

In order for the operating system to use hardware efficiently, it must have a fast access time and disk bandwidth. Access time is the amount of time required to read data from memory, while disk bandwidth is the total number of bytes that are transferred. Access time involves moving the read/write heads to the correct track (referred to as seek time), electronically switching them to the correct surface, and having them wait for the correct sector for the purpose of rotating beneath the heads (referred to as latency time). Access time also involves taking the time to perform data transfers between the disk and main memory (referred to as transfer time). Meanwhile, disk bandwidth involves taking the total bytes transferred and dividing them by the total time between the first service request and the last transfer completion.

To ensure efficient utilization of disk space and access speed to files, three common methods are conducted: contiguous, chained (linked), or indexed allocation. Whatever the method, disk management will require one of these methods to obtain information about free disk space.

Contiguous allocation involves determining a file’s maximum size upon creation, which will never be able to be exceeded. Each file will have a directory that contains the location of its starting block and the number of blocks present. This method works particularly well since it reduces head movement during file access and ensures straightforward access.

Chained (Linked) allocation involves associating each file block with a pointer to the next block randomly, allowing files to grow with incremental allocation of blocks. Although this method avoids a number of problems, having random accesses causes unreliable circumstances. Not to mention, file access is problematic since only sequential access is possible.

Lastly, indexed allocation involves using an index to track file block locations directly. Users who assume this method can declare the maximum file size as well as allocate a file header with pointers large enough to point to every file block. Although this method ensures fast lookups and access, file blocks can be spreaded all over the disk which can conflict with performance.

As files are deleted, the disk manager must monitor a free space list, which can be implemented in three different ways: by a bit map or bit vector, by a linked list, or by a free sequence list.

* Bit maps or bit vectors represent disk blocks with one bit—either a 1 or a 0. “1” indicates that a disk block is “occupied” while “0” indicates that a disk block is “free”.
* Linked lists, as implied above, are pointers residing in the first free block that point to the next free block and so on.
* Free sequence lists keep a pointer to the first free block of each sequence and record the total number of blocks that are present in each sequence. Any allocation method can use this method—especially contiguous allocation.


**Disk Scheduling**

Any disk will have a number of I/O requests that if selected randomly will result in the worst possible performance. To remedy this problem, operating systems use a technique called disk scheduling which can be classified as any of the following:

* First Come First Serve (FCFS) serves requests in the order that they are reached.
* Shortest-Seek-Time-First (SSTF) serves requests with the lowest seek time from the current head position.
* Circular-Scan (C-Scan) involves moving the head from one end of the disk to the other, serving any requests that come along the way. Upon completing a rotation, it returns to the start of the disk without serving any requests on the trip back.
* Circular-Look (C-Look) involves moving the arm up to the last request in each direction then reversing its direction immediately.

Scheduling the services of disk I/O requests will not only ensure that the disk runs better but the operating system as a whole.


**Guiding Questions**

I have used cloud storage in the past before, specifically for playing certain video games over the cloud. Although they are a good alternative to playing games from local storage, I prefer local storage over cloud storage because it operates smoother and has less difficulty accessing data. Depending on the type of cloud storage, performance can dip and—in the case of a game—cause slowdown and input delays. By comparison, local storage appears more reliable since it can better manage data and run smoother.
 
Based on the storage management handout, I think indexed allocation is the best method for allocating hard drive space because it has a number of the other two’s strengths with very little weaknesses. Although chained allocation can link file blocks effectively, it has very unreliable access due to its randomization and only sequential access is possible through this method. And although contiguous allocation has both sequential and direct access and tells you a file’s maximum size right off the bat, finding space for new files can be problematic and you mostly never know the exact size of a file in advance. As for indexed allocation, not only does it solve external fragmentation problems but also problems involving file growth. Even though file access can be all over the place, this method works the best in my opinion because it makes up for the other two methods while allowing for fast lookups and access capabilities.
