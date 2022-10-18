**Windows Command Prompt vs. PowerShell**

To manage a Windows client and server OS from the command line, there exists two purpose-built options: the command prompt and PowerShell. The command prompt is the most common and universally recognized option and has been part of the Windows system since Windows NT. On the other hand, PowerShell is the newer and more powerful option that manages all modern Windows versions and various other platforms like Microsoft’s Exchange, SQL Server, and cloud services like Office 365 and Azure Active Directory. PowerShell’s greatest advantage is its extensibility since the command prompt is limited as an interpreter. But perhaps equally advantageous is PowerShell’s ability to take objects and sort, group, select, compare, measure and tee them without special coding. For example, when writing a script to create a backup admin account, the first step is to determine if such an account exists. To do so in the command prompt, we can run the net user command to return the user and if it does not exist an error will appear. The ERRORLEVEL variable can then be utilized for further clarification. With PowerShell, however, the output of such information is much quicker and can immediately identify whether or not the account already exists. PowerShell scripts are also easier to read and understand because of the verb-noun combinations it involves. Although the command prompt is helpful, PowerShell skills will get you a lot further and format data in a more useful way.

Many commands can be used in the command prompt like dir or cd. However, in a few situations, the best command to run is powershell. If running Windows Server Core, you can use the SConfig tool which is a vbscript file that runs basic configuration commands like configuring networks and service features. If running Windows Preinstallation Environment (WinPe) and Windows Recovery Equipment (WinRE), both can be configured to boot using a command prompt and provide tools to prepare a device for imaging and troubleshooting in the event of startup issues. Lastly, when looking for events through the Event Viewer, we can utilize XPath filtering by specifying the /f parameter—allows us to set the format to XML or RenderedXML (the former format is not desirable here).


**An Overview of Basic Operating Systems**

As established, computers require software to operate and the operating system coordinates all of these interactions between the user and the computer. An operating system can be a graphical user interface (GUI) or a command-based interface—or even contain both. It contains commands and functions that are discernible by both the user and the computer as well as handles file and disk management.

A file is an electronic container that holds computer code or data. Think of a file as a box full of bits or electronic pieces of paper entailing information. Meanwhile, a folder holds files and potentially other folders in Windows Explorer which can create, copy, or move other files or folders.

The command prompt can also be utilized to enter and evaluate commands specific to the operating system. On Windows Vista and 7 systems, the command prompt can be accessed by opening the Start button menu, selecting All Programs, clicking on Accessories, and double-clicking on the command prompt. On Windows 8 systems, the command prompt can be accessed by locating the tile under Windows System. And on Windows 10 systems, the command prompt can be accessed by typing “command” in the Search the web and Windows textbox and selecting the command prompt from the search results. Some actions in the command prompt will require administrative access to execute. In the event of this, right-click on the command prompt option and select Run as administrator. Then you should be able to execute the desired commands.


**An Overview of Basic Windows Usage**

As any Windows user knows, the logon screen is the first thing presented when the computer starts up. To login and initiate the system, the user simply types in the appropriate ID and password. Upon logging in, the desktop appears. The desktop is the area that is like the central hub for a Windows computer. In Windows Vista and 7 systems, the desktop displays a GUI environment where all work on the system is performed. It is also the interface between the user and the computer’s files, applications, operating system, and installed hardware—which are all specified by individual icons.

Instead of a desktop, Windows 8 systems have a Start screen that contains tiles instead of icons. Files and applications here are still accessed the same way as on a desktop; the difference is merely cosmetic. In particular, Windows 8 systems have a live tile which represents an application with content that changes periodically like weather, news, and photos. It also has hot corners which allow different options to be displayed from one of the four corners of the screen. Hot corners ultimately allow for quick access to a certain application.

Finally, Windows 10 systems give users the freedom to choose the desktop style they desire whether it be reminiscent of a Windows Vista/7 system or a Windows 8 system. In the event that the desktop is cluttered with icons, the user can right-click an empty desktop space, hover over View, and select the Auto arrange icons to better organize the space.


**Windows 10 Desktop Components**

Although the Windows 10 desktop looks similar to the Windows 7 desktop, it can also use the Windows 8 Start screen or a combination of the two. On a Windows 10 desktop, the search function is built into the taskbar and appears as a search icon. With a feature like Cortana, users can even type or speak a question and they will be provided with a direct answer.

Through the Start icon, users can also access the power options as well as view installed applications in alphabetical order. In particular, Windows 10 systems can also access a feature called the Task View. This feature enables users to view thumbnails of open applications and easily select which application to access. It also allows users to create more than one desktop for the computer which adds even more benefits to more modern Windows systems.


**Managing Windows Files and Folders**

As a technician, it is important to know how to create, delete, and move files and folders as quickly and error-free as possible. How each file and folder is referenced is just as important. In the Windows or File Explorer, each drive on a computer is represented by a drive letter followed by a colon. The hard drive partition, for instance, is represented by c:. Every file and folder in the system can ultimately be managed here.

Files are kept on some type of media like a flash drive, hard drive, tape, or optical disc. Each file on these media is given a filename for appropriate reference and can be saved in one of the following libraries: Documents, Music, Pictures, and Videos. Thankfully, case is not something that needs to be considered when searching for a file.

In older operating systems, folders were called directories and are still often referred to as those to this day. Consequently, a folder within a folder is referred to as a subfolder or subdirectory. Folders and filenames can contain any character, number, letter, and space except the forward slash (/), quotation mark (“), backslash (\), vertical bar (|), question mark (?), colon (:), and asterisk (*).

Every file and folder has a name and an extension—a code that indicates the format of the file—which are each separated by a period. Normally, Windows applications automatically add extensions to the end of filenames but do not automatically show the extensions themselves. However, the extensions can be viewed by unchecking the Hide extensions for known file types checkbox in the Folder and search options of Windows Explorer. Every file will be saved to a specific folder or library with a certain extension accompanying the filename. Common extensions include:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5ecae2e5-7fff-9a3b-62fb-d0c23607ceb3"><div dir="ltr" style="margin-left:0pt;" align="left">

Extension | Purpose or Application
-- | --
AAX | Audible enhanced audio file
AI | Adobe Illustrator or Corel Trace
BAT | Batch file; executes commands from one file
BMP | Bitmap file
CAB | Cabinet file; a compressed file that holds the operating system or application files
COM | Command file; an executable file that opens a tool or application
DLL | Dynamic Link Library file; contains an executable code usable by more than one application
DOC or DOCX | Microsoft Word
DRV | Device driver; software that enables an operating system to recognize a hardware device
EPS | Encapsulated postscript file
EXE | Executable file that opens an application
GIF | Graphics interchange file
HLP | Windows-based help file
INF | Information or setup file
INI | Initialization file; used in older Windows systems
JPG or JPEG | Joint Photographic Experts Group file format (graphics file)
MPG or MPEG | Movie clip file
ONE | Microsoft OneNote file
PCX | Microsoft Paintbrush

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-bd1a0e60-7fff-2539-2117-95d3a40d4f43"><div dir="ltr" style="margin-left:0pt;" align="left">

PDF | Adobe Acrobat (portable document format)
-- | --
PNG | Microsoft Paint or Snipping Tool
PPT or PPTX | Microsoft PowerPoint
RTF | Rich text format
TIF or TIFF | Tag image file format
TXT | Text file
VXD | Virtual device driver
WPS | Microsoft Works text file
WRI | Microsoft WordPad
XLS or XLSX | Microsoft Excel
ZIP | Compressed File

</div></b><!--EndFragment-->
</body>
</html>

In order to accurately locate files, paths are utilized. Paths for files show up at the top of the File Explorer window and the filename shows within the Documents folder. In Windows Vista and 7 systems in particular, the full path does not show automatically but can still be highlighted by clicking to the right of the words in the address bar.


**Searches, Indexing, and Editing the Windows Registry**

The Folder Options window in the File Explorer can be used to help search for files by typing a filename or phrase within the search textbox. The Start Search textbox can also be used to search for files to the same effect. With Windows 8 systems, the Search charm can be used to locate files. And with Windows 10 systems, the Cortana search feature can be used to locate files respectively.

Windows 8 and 10 systems always include filenames and data within the files. How the system goes about searching for information is affected by the Windows index feature which involves a process called indexing. Indexing is the process of quickly searching for files and folders in common locations including the libraries, Start menu, and Internet Explorer. In addition, the index is used by default in these systems for searching for files. Index files can also be modified by using a search function and typing “indexing” and accessing its settings. If the user does not desire a file to be indexed and easily found when modifying the settings, they can access the file’s properties and disable the Allow this file to have contents indexed in addition to file properties option to ensure indexing does not take place.

Specifically, most changes to Windows systems are accomplished through the various Control Panels, but in some cases the only way of doing so is editing the registry directly. Depending on the operating system, one or two registry editors are available from a command prompt: regedit and regedt32. When editing the registry, if you click the arrow beside a subtree on the left-hand side, more subkeys will appear and, in time, values. These values will typically be formatted as a hexadecimal sequence and will help you determine what must be changed in the system to fix a problem. Before making any changes to the registry, always back it up in the event that changes do not work properly. This will ensure that the changes can be reversed without harming the system.