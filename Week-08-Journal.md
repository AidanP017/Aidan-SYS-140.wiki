**An Overview of I/O Interface**

It is recognized that one of the components a motherboard requires to operate effectively is quality input and output ports. However, input and output ports are also important for a method that involves transferring information between internal storage and external I/O devices called **I/O Interface**.

The CPU is interfaced using special communication links connected to any computer system. These links are consequently used to resolve the differences between the CPU and the peripheral devices. The binary information that is then received from an external device is usually stored in and supplied by the memory unit. The CPU’s only purpose in this case is to simply process the information as it is sent to the external device.

Data transfer to and from the peripheral devices can be performed in any one of three ways: Programmed I/O, Interrupt-Initiated I/O, and Direct Memory Access (DMA).

**Programmed I/O** involves initiating data transfers using set instructions in the corresponding computer program. The initiation in this case requires constant surveillance by the CPU of the peripheral devices. The CPU will remain in the loop until the I/O device indicates that the data transfer is ready to be performed.

Secondly, **Interrupt-Initiated I/O** involves using an interrupt facility and special commands to inform the interface to issue an interrupt request signal in the event that data is available from any device. Concurrently, the interface keeps monitoring the device while such events take place. When an external interrupt signal is detected, the CPU pauses the task it is performing momentarily to process the I/O transfer.

It is important to recognize that both Programmed I/O and Interrupt-Initiated I/O require intervention of the processor to transfer data and said transfer must transverse a path through the processor. Consequently, the I/O transfer rate is limited by the speed the processor can test and service a device, plus the processor is tied up in managing I/O transfers and already has a number of instructions to execute. Ultimately, the processor can only handle so much at once so its capabilities here are restricted.

Lastly, there is **Direct Memory Access (DMA)** which involves using the peripheral devices and memory buses to directly communicate with each other and removing the intervention of the CPU. Because of this, the CPU is placed in an idle state and unable to control the memory buses. DMA involves two transfer methods using the DMA controller: Burst Transfer and Cyclic Stealing. **Burst Transfer** involves transferring a block of data in line with the transfer rate of the device. It uses a register as a byte count and releases the DMA controller upon the byte count reaching zero. The intervention of the CPU, as noted, is halted during this process. Conversely, **Cyclic Stealing** involves transferring one word at a time as the CPU delays its operation for solely one memory cycle. It buffers the byte into the buffer and transfers the byte at the system bus speed after informing the CPU that the device has 1 byte to transfer.


**The Difference between Programmed I/O and Interrupt-Initiated I/O**

When comparing these two types of data transfer for peripheral devices, the module of Programmed I/O is simpler to program and understand but ultimately treated as a slow module. Although the CPU will stay in the loop until the device is ready for transfer, this process can lead to performance dips and cycle wastage since the CPU is refraining from handling operating processes until the device does its job. On the other hand, the module of Interrupt-Initiated I/O is faster and capable of enhancing system performance to some extent, but it is ultimately more tricky and complicated to grasp. Fortunately, this process does not require the CPU to stay in the loop and thus allows the CPU to continue operating as intended until it is interrupted to assist the device in transferring data.


**Serial Transmission Versus Parallel Transmission**

There are two methods used for transferring data between computers: Serial Transmission and Parallel Transmission.

**Serial Transmission** involves flowing data-bits from one computer to another computer in bi-direction—two flows of traffic being transferred simultaneously over the same cable. One bit flows at one clock pulse and it is more appropriate for transmissions of a longer distance.

**Parallel Transmission** involves flowing many bits in unison simultaneously from one computer to another computer. It is both the faster method and the more appropriate for transmissions of a shorter distance. It can also transfer 8 bits—each having a start and stop bit—at a time.

Serial Transmission is ultimately simpler since it is more cost-efficient and used for transmissions of a longer distance, however it is consequently slower and only uses one communication link to transfer data. On the other hand, Parallel Transmission is a lot more expensive and complex but far faster since it uses multiple communication links to transfer data and does not require any converters to operate effectively. Ultimately, Serial Transmission is better valued in terms of reliability while Parallel Transmission is better valued in terms of efficiency.


**Guiding Questions**

For a keyboard, the I/O control method that would be best suited is Direct Memory Access because it allows the I/O module to manage the device’s data without the CPU’s intervention. Keyboards process a lot as they are used and the CPU can only assess so much at a time. Having the I/O module, in turn, assume direct control over the keyboard’s data allows these issues to be avoided and the CPU to operate as it should. The I/O module should also use character I/O for the keyboard since it is processing word rather than byte data. Block I/O is more suited for disk drives and character I/O is more suited for user processes.

One I/O scenario where serial transmission would be better than parallel transmission is with a USB device. USB devices have a singular cable and only feed from one source to another like a charger port to an electric outlet or vice versa. Serial transmission ultimately works better here because the data that needs to be transferred is transferred more directly between the sources. Serial transmission is the slower method, but it is also the more direct method since the data is transferring from one source to another.