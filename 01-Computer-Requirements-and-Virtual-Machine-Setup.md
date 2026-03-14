**March, 2026**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  
*Judd F. Hulquist, PhD (<judd.hultquist@northwestern.edu>)*  
*Lacy M. Simons, MPH (<lacy.simons@northwestern.edu>)*  

---

## Introduction

While the software used in this workshop can be installed on nearly any modern operating system (PC, Mac, Linux), in practice the differences between computer architectures, operating system versions, and the computing environment including other pre-installed software and settings can make installing and running even the limited software we are using here difficult in a workshop setting. 

To try to minimize an otherwise frustrating and time-consuming process for everyone, we will instead be making use of a [virtual machine (VM)](https://www.vmware.com/topics/glossary/content/virtual-machine.html). Basically this is a "computer within a computer" with its own operating system, software, and functions completely independent of whatever the "host" operating system is of your laptop or desktop computer.   

The **pros** of using a virutal machine here is that for many computers, the excercises should essentially run the same for everyone without software conflicts or many errors that would reqiuire a lot of time to troubleshoot. It's like everyone will be using the same computer.

The **cons** are that for this workshop we will be limiting the memory and storage of the virtual machine. This reduces the usefulness of the virtual machine we will use for much beyond the workshop exercises.  

**Another con** is that virtual machines tend to run somewhere between a bit to a lot less efficiently than an operating system installed directly onto your computer. But for the short excericses in this workshop, this shouldn't make too much of a difference. 

**Long story short:** If you want to start applying the lessons of this workshop to your own data, you'll probably want to take the time to install the software we use directly onto your own computer or a workstation. We'll provide some instructions during the workshop that should help you get started. 

## Hardware requirements

**Operating System**: Windows 10 or 11, Mac, or Linux

**Processor**:  

* Preferred: 64-bt Intel or AMD x86 processor, at least 2 GHz recommended
* Alternative: ARM "Silicon" processor (i.e. 2020 or newer Macs)

**Memory**: Minimum of 4 Gb (8 Gb or more preferred)

**Hard disk space**: Minimum of 40 Gb of free space

**Connectivity**: We will use a minimum of network connectivity  throughout the workshop for access to online syllabus materials and example data downloading.  

## Virtualization software

You will need a software application to create and run the VM image. 

RECOMMENDED: <a href="https://www.virtualbox.org/"><img src="images/vb.png" width="60"/>**VirtualBox**</a>  

OTHER OPTIONS (PAID): 
<a href="https://www.vmware.com/products/workstation-player.html"><img src="images/vmware_wp.png" width="40"/>**VMWare Workstation Player**</a> (PC or Linux) OR <a href="https://www.vmware.com/products/fusion/fusion-evaluation.html"><img src="images/vmware_f.png" width="40"/>**VMWare Fusion**</a> (Macs)

> [!WARNING]
> If you have a newer Mac with a Silicon chip (M1/M2/M3) then Virtual Box may not work on your system. Try an installation and if it doesn't work, instead use [UTM](https://mac.getutm.app/) following the [instructions below](#utm-instructions-mac-silicon-).  
> Install UTM from Github using the following link: <a href="https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg"><img src="images/utm.png" width="60"/>**UTM**</a>

### Enabling Virtualization on Windows

> [!IMPORTANT]
> For Windows 11 you may need to install the Visual C++ v14 Redistributable package before you can install VirtualBox. You can obtain it from [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170), install, and reboot.

Windows 10 or 11 usually have virtualization turned on by default, however if you have an older system and/or try to follow the instructions below and receive an error message from VirtualBox that says "VT-x is disabled in the BIOS for all CPU modes" or a similar message, you may have to change some BIOS settings to enable virtualization. This is a little different for each processor or computer manufacturer, but some general instructions for enabling this setting can be found [here](https://support.microsoft.com/en-us/windows/enable-virtualization-on-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1) for Windows 11 or [here](https://www.simplilearn.com/enable-virtualization-windows-10-article#how_to_enable_virtualization_in_windows_1011) or [here](https://www.minitool.com/news/enable-virtualization-windows-10.html) for Windows 10. 

---

# Boot the workshop VM

## VirtualBox Instructions <img src="images/vb.png" width="70">

We are using the Linux operating system for all activities in this workshop. Nearly all of the most-used software in genomic analysis is written for Linux systems. Linux systems can have a graphical user interface (GUI) similar to Windows or MacOS but can be used most effectively for genomics via the commannd line terminal. 


> [!NOTE] 
> There are many different "distributons" or "flavors" of Linux with different characterisitcs and features. For this workshop we will be using [Lubuntu](https://lubuntu.me/) as it is very minimal and runs more smoothly in a VM than a more fully-featured Linux distribution like the more popular [Ubuntu](https://ubuntu.com/desktop), for example. 

1. Copy the "PathoGen-2026.ova" file to your computer. 

2. In VirtualBox click File > Import Appliance and navigate to the PathoGen-2026.ova file. 

3. Click the green arrow ("Start") to boot the virtual machine. 


## UTM Instructions (Mac Silicon) <img src="images/utm.png" width="60">

1. Copy the "PathoGen-2026.utm" file to your computer.

2. In UTM click File > Open and navigate to the file. 

3. Click the "Play" button next to the PathoGen-2026 icon in the left side bar.


In both cases the username is "pathogen" and the password is "workshop"


**[Back to table of contents](Home)**

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
