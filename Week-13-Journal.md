**CIA and Information Security**

Information system security can be characterized in various ways. One model adapted from the _National Training Standard for Information Systems Security Professionals_ characterizes information security in three dimensions:

1. Information security concerns the **confidentiality, integrity, and availability (CIA)** of its systems that can vary based on the organization’s mission.
2. Information exists in processing (i.e. RAM), storage (i.e. disk), and transmission (i.e. wire), so each component must be safeguarded appropriately.
3. Security measures are required for organizations to mitigate risks effectively.

**Confidentiality** refers to information that is assured to be readable and interpretative only by authorized personnel. Protective measures might include implementing procedures that prevent malicious and accidental disclosure of information to unauthorized persons.

**Integrity** refers to information that is assured to be intact, correct, and authentic. Protective measures might include the detection and prevention of unauthorized creation, modification, or destruction of information.

**Availability** refers to assurance that authorized users can access and deal with information assets, resources, and systems when necessary. Protective measures might include sustaining accessibility to information despite interference surrounding system failures and attempts to obstruct availability.

In addition, there are three main measures to implement and sustain information security: **policy and procedures**, **technology**, and **knowledge management of network administrators and users**.

**Policy and Procedures** defines the organization's rules and expectations for access, protection, and accountability for the system’s information assets and resources. Procedures can include proper conduct of sensitive information and instructions to handle security incidents.

**Technology** defines the measures that enforce policies, defend against system vulnerabilities and threats, and facilitate quick response to security incidents. Procedures can include establishing network firewalls, controls for file access, tools for monitoring the system and network, and authentication technologies for users.

**Knowledge Management of Network Administrators and Users** defines the core responsibilities for information security and knowledge regarding executing appropriate measures to sustain and improve system assets and resources. Procedures can include constructing and safeguarding information security.

In general, information might be accessed via a system’s local memory (processing), physical media (storage), or transmission within and between systems. However, unauthorized readers can still access content from discarded materials if media or other output are not fully erased or destroyed, therefore how confidential information is disposed is also critical. Backup media like tapes, CDs, and DVDs should be treated with similar care.

The underlying goal of information security is to defend and sustain the CIA properties of its systems.


**An Overview of Internet Security and Remote Accessing**

There are two important factors to consider about information security:

1. No system should connect to the Internet without some form of antivirus and antimalware software.
2. Security alerts from antivirus and antimalware software, browser applications, and the operating system should be heeded when protecting information.

Although most high-quality antivirus software does cost money, plenty of free antivirus software is available and can be downloaded from reputable websites. Caution, however, should still be exercised since some antivirus software can look convincing but ultimately be littered with viruses. Microsoft Vista, 7, 8, and 10 systems also come with Windows Defender which operates with browser applications to detect spyware.

In the event of malware, its symptoms can be widespread and might include dips in system speed, frequent crashes, system locks, abnormal application behavior, missing files or changes in their attributes, hijacked emails, and messages that deny system access. When malware does occur, conduct the following:

* Identify malware symptoms.
* Quarantine the infected system.
* For Windows machines, disable _System Protection_ in the settings.
* Remediate the infected system. This may include updating antimalware software and rescanning the system for apparent security issues.
* Schedule antimalware scans and run frequent updates.
* For Windows machines, re-enable _System Protection_ and create a new restore point.
* Be educated on the best practices of security.

If problems still persist, try booting the computer into _Safe Mode_ and running the virus checker through there. The _msconfig_ utility can be utilized to isolate a startup application that might be causing such problems. The _SFC /scannow_ command can also be utilized in the event that operating system files need to be replaced or repaired.

Digital security certificates can also be used to authenticate and secure system information and typically contains a public key to unencrypt messages, sender information, and the validity period of a certificate. If you choose to trust a self-signed certificate that indicates specific information, navigate to the _Tools_ in Internet Explorer or Microsoft Edge and ensure the website’s URL is accurate. From there, refresh the webpage and later remove the URL if any certificate errors become apparent.

Any computer connected to the Internet should be connected behind a firewall, which protects one or more computers from outside attacks. Firewalls can be a software application or hardware device that connect to another network and hence are extremely useful for individual computers and home and business networks. Firewalls in corporate environments can create areas called **demilitarized zones (DMZs)** which include servers such as web or application servers that reside within it and can be used by customers without being let into the network in some form.

With an internal corporate network in particular, the presence of two firewalls can establish a DMZ where one firewall is connected between the Internet and the DMZ while the other firewall is connected between the DMZ and the corporate network. **Network Address Translation (NAT)** and **Port Address Translation (PAT)** can also connect to routers specifically, the former to translate a company’s private addresses into public addresses that can be routed over the network and the latter to act as an extension to NAT and allow multiple devices to be connected to a network.

In order to provide remote access to network devices, **virtual private networks (VPNs)** might be used to secure connectivity to a remote location across an unsecure network. Users might also apply hidden shares to access something from their remote computer without making it visible to other users.


**An Overview of Wireless Network Security**

Originally, security was disabled by default in network systems which contributed to a lack of knowledge about default passwords and figured wireless settings. But today, **wireless local area networks (LANs)** are more secure and wireless technologies like Bluetooth use a modified version of **Secure and Fast Encryption Routine (SAFER+)** to better protect information.

**Wireless access points (APs)** are also important for wireless LAN to connect to a wired network. As a result of data transmission over air, data can also be viewed using frame capturing software like packet sniffers or analyzers on a computer that has installed a **wireless network interface card (NIC)**. Therefore, wireless devices can work in conjunction with APs to allow for transmitted information to be captured.

When reconsidering firewalls, it is important to note that they do not prevent outgoing wireless data from being hijacked. Therefore, understanding network security measures and what will work best for the system is always a must to ensure.


**Guiding Questions**

You would boot a system into _Safe Mode_ to run an antivirus scan so that way your computer is protected from outside interference that otherwise could obstruct your system. It acts as a buffer between a user and a hacker and allows a user to specifically address problems occurring in the operating system without a hacker’s notice. And just as importantly, _Safe Mode_ allows a computer system to be booted diagnostically when it can not be booted normally.

It is a bad idea to restart a computer after a suspected infection, especially if the infection is not addressed prior. Doing so can prevent you from booting your system normally or being able to address the suspected infection. Also, doing this can cause a hacker to lock you from logging back into your computer and thus prevent you from counteracting the hacker in the event that they steal personal information and data without your influence or protection.

Three security features that could be implemented for Wi-Fi security are **Wi-Fi Protected Access (WPA)**, **Wi-Fi Protected Access 2 (WPA2)**, and **Wi-Fi Protected Setup (WPS)**. WPA is an improved version of **Wired Equivalent Privacy (WEP)** that uses **Temporal Key Integrity Protocol (TKIP)** or **Advanced Encryption Standard (AES)** to improve Wi-Fi security and can change encryption keys when safely sharing information. WPA2 is an improvement in itself as well and includes dynamic negotiation between the wireless access point and the client for authentication and encryption, which makes it very potent for securing wireless networks. Lastly, despite some apparent security issues, WPS can work well and supports several devices including computers, access points, consumer electronics, and phones. It can also configure a wireless network in one of four ways including by entering a **personal identification number (PIN)**, attaching a USB device to the wireless access point or wireless device for configuration information, utilizing **push-button configuration (PBC)**, and applying a **near field communication (NFC)** between the wireless device and the wireless access point.