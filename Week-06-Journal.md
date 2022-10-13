**System Utilities**

Many operating systems include programs known as utility programs. These are system software that enable users to perform maintenance tasks related to computer management. The most common utility functions include file management, search, and compression; viewing images; program uninstallation; disk clean-up and defragmentation; file and disk back-up; screensaver setup; virus protection; spyware and adware removal; filtering of internet content; media file playback; burning optical discs; and computer securement in the event of unauthorized access.

Each function serves to carry out the following:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a44a42cf-7fff-9408-e8e1-6daa9a259e3b"><div dir="ltr" style="margin-left:0pt;" align="left">

Function | Purpose
-- | --
File Manager | Manages files by displaying multiple files on a storage medium, organizing files in folders, configuring and sorting files and folders, and creating shortcuts for files.
Search Utility | Locates files based on specific criteria like words contained in the file, the date of the file’s creation or modifications, the size of the file, the location of the file, or the owner or author of the file.
Image Viewer | Allows users to display, copy, and print graphic file content like a photo and allows images to be seen without using an image-editing program.
Disk Clean-Up | Locates and removes unnecessary files like downloaded program files, temporary internet files, or any files that are unused or undesirable from system storage.
Uninstallation | Removes programs and any associated entries—information recorded whenever the operating system installs a program.
Disk Defragmentation | Reorganizes files and unused space on a hard disk so the operating system can access data more quickly and thus improve program performance.
Utility Back-Up & Restoration | Allows users to copy or back up files or a hard disk in its entirety to another storage medium like an external hard drive, optical disc, USB flash drive, or tape to free up storage space. Backup files must be restored to their original form in order to be used in the future.
Screensaver Setup | Displays moving images on a computer screen when no keyboard or mouse activity occurs for a certain period of time. Users can even configure their screensavers to require a password to deactivate and strengthen security.
Personal Firewall | Detects and protects a computer from unauthorized instructions and monitors every transmission to and from a computer system.
Antivirus Programs | Provides integral protection for a computer against viruses and removes any found in memory or incoming files.
File Compression | Shrinks the size of a file to free up storage space and improve system performance.
Media Player | Allows images and animations to be viewed, audio to be listened to, and videos to be watched. It can also organize media files, convert said media files to different formats, allow media to be purchased from an online store, burn audio CDs, and transfer media to portable players.

</div></b><!--EndFragment-->
</body>
</html>


**The Microsoft Management Console**

The Microsoft Management Console, otherwise known as the Computer Management Console, is ultimately the mother lode of tools for an IT technician. It holds snap-ins which are responsible for maintaining a computer system. It allows shared folders and drives to be managed, services to be initiated or uninitiated, and performance logs and system alerts to be monitored. It can also access the Device Manager to troubleshoot hardware problems.

The Console is a tool that can be accessed with just a few file searches. It is accessible by opening the System and Security Control Panel and selecting Administrative Tools, then locating Computer Management.


**Managing Services And Applications**

One of the major tool categories of the Computer Management Console is Services and Applications, which shows access to Services and WMI Control. On top of these applications, the category can also access services related to Telephony and Indexing depending on the computer and what is loaded on it.

Any application that can be started using the tool or configured to start up when a computer boots is known as a service. In the event that a service fails, a function called the Recovery tab can be utilized to determine the cause of the problem and the means to fix and restart the system.


**An Overview of the Windows Boot Process**

Windows has a variety of ways to be booted and, depending on the method, may require additional BIOS/UEFI configuration to be booted properly. The following are some of the most common boot processes that can be carried out.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e2312d31-7fff-8991-e20c-b41a0db11380"><div dir="ltr" style="margin-left:0pt;" align="left">

Boot Option | Description
-- | --
Internal Hard Drive Partition | The most common method applied to boot Windows on a computer that can also help better protect data.
CD-ROM or DVD Optical Disc | Involves inserting a disc into the drive in the case of troubleshooting scenarios.
USB | Involves installing an operating system on a USB device that must be supported by the computer.
External/Hot Swappable Drive | Operates similarly to USB and allows the operating system to boot from an external device.
SSD/Flash Drive | Allows the operating system to boot from a flash device. This is especially popular with mobile devices.
Netboot | Enables Apple Mac computers to boot from the network.
Preboot Execution Environment (PXE) | Involves booting from a computer image residing on a network device and is commonly used to boot a computer over a network.

</div></b><!--EndFragment-->
</body>
</html>

If installing Windows on older operating systems, determining which method to apply must be done carefully since the older systems overwrite the MBR, boot sector, and boot files upon setup.


**Advanced Boot Options & The Startup Settings Menu**

In the event that Windows boots improperly, the Windows Advanced Boot Options menu can be utilized to troubleshoot any problems. Below are some of the commonly available options for troubleshooting.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e5952374-7fff-b655-ad93-6ad2a8051752"><div dir="ltr" style="margin-left:0pt;" align="left">

Boot Option | Description
-- | --
Safe Mode | Uses a minimum set of drivers and services to initiate Windows. It ultimately puts the computer in a “barebones” mode in order to troubleshoot problems.
Safe Mode with Networking | Involves the same boot process as Safe Mode but includes a network interface card (NIC) driver.
Safe Mode with Command Prompt | Involves the same boot process as Safe Mode but does not use Windows Explorer. Rather, it uses a command prompt to troubleshoot.
Enable Low-Resolution Video (640x480) | Applies when Safe Mode does not work and the default video driver is suspected to not be working.
Last Known Good Configuration | Applies when a recent change causes the system to boot improperly. Any previous configuration changes will be lost if this method is applied.
Debugging Mode | Sends debugging information through the serial port to another computer running a debugger program.
Enable Boot Logging | Enables a log for startup options except the Last Known Good Configuration option; referred to as ntbtlog.txt.
Disable Automatic Restart on System Failure | Prevents Windows from automatically rebooting after a system crashes.
Disable Driver Signature Enforcement | Allows improperly-signed drivers to load during startup.
Start Windows Normally | Restarts Windows with the aim of booting the system normally.
Repair your Computer | Applies when system recovery tools are installed on the hard disk.
Reboot | Simply restarts the Windows system.
Disable Early-Launch Antimalware Protection (Windows 8 and higher) | Deactivates any antimalware protection to troubleshoot and boot the system.

</div></b><!--EndFragment-->
</body>
</html>

Some computers might not have a Startup Settings option. In the event of such an instance, select Advanced Options to access tasks. An option such as Disable Driver Signature Enforcement will work well in such a case.


**System Configuration Utility**

The System Configuration Utility is a program that troubleshoots Windows startup problems by disabling startup programs and services individually or consecutively. It also reduces the chances of making typing errors, deleting files, and any other technical misfortunes occurring.

The Utility program is divided into five sections: General, Boot, Services, Startup, and Tools. Each of these sections and their functions are detailed in the table below.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-eb13970c-7fff-7d8f-39f8-263c9ed40598"><div dir="ltr" style="margin-left:0pt;" align="left">

Section | Function
-- | --
General | Manages three startup options including Normal startup, Diagnostic Startup, and Selective startup. Normal startup is the default option and loads every device driver and service as normally intended. Diagnostic startup is applied when you want to create a clean environment for troubleshooting. And Selective startup—the most common option—allows you to pick which startup options load to more accurately locate the cause of boot problems.
Boot | Enables control and modification of the Windows boot environment. It selects the default operating system as well as establishes the time until the system can load if no other system is chosen from the boot menu in a multiple operating system situation. This tab also defines the number of processors and maximum memory used to boot the system if less memory is desirable.
Services | Disables and enables boot services such as antivirus programs or printers to troubleshoot problems.
Startup | Allows users to enable and disable Windows-based startup programs.
Tools | Allows options like Task Manager, Performance Monitor, and Internet options to be launched; each of which need to be changed during a startup issue.

</div></b><!--EndFragment-->
</body>
</html>

**Task Manager**

Lastly, there is the Task Manager, a Windows-based utility that displays applications currently loaded into memory. It also displays any running processes as well as details of memory. But the most common function of the Task Manager is to terminate programs that have quit responding to the system. The Task Manager is also a great way to get a graphical overview of the system’s performance or which programs use a large amount of memory.

In Windows 7 and higher, the troubleshooting tool can also be utilized to list and configure system programs. However, this is a process that requires a lot of patience since the operating system is analyzing a lot of information. In the event that issues occur or the Task Manager does not appear, power down the computer and reboot it. Ultimately, patience is highly important in such a scenario.


**Guiding Questions**

Of the three tools available in the System Management console, I think I would find the Event Viewer to be the most useful when doing my day-to-day computing tasks because it would allow me to monitor numerous events in the system and effectively pinpoint problems when they arise. I do not really share folders with other users nor do I need to schedule a lot of tasks for my computer. That being said, I would like the benefit of checking the status of events as I am performing processes that involve them. That way, if I see something go wrong, I can instantly address it rather than struggle for some time to locate it.

The usefulness of a tool like Windows Task Manager is that it allows you to see what applications are loaded all in one place and allows you to stop programs that have no reason to remain in the system. I have not used the tool that much in the past, however I know it is a tool that I can really benefit from. I tend to leave a lot of applications running—some of which I may fail to recognize—so using Task Manager will not only help me know exactly what is running on my computer but how I can better manage it all as well.