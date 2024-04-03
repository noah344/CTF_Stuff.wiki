# Create Your VM
It's generally recommended that you use a VM to navigate through the various challenges you'll face in a CTF.

## What is a VM?
VMs (or Virtual Machines) are virtualized versions of an operating system running on another operating system.  Generally you have three things: A host, a Hypervisor, and the VM itself.  

Consider the host to be your physical machine.  Your operating system is installed on it which uses all of your machines resources.  

A hypervisor is a piece of software used to manage and create VMs.  There are many different types of software out there that can be used, but the most commonly used for personal use is VirtualBox.

VMs will sit inside of a hypervisor and use chunks of the physical hardware emulated as virtual hardware to run the virtual operating system.

Here's Microsoft's much better explanation:  https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-a-virtual-machine

## Why use a VM?
Simply put, VMs are inherently significantly more secure than a base operating system.  Generally speaking, it's impossible for an attacker to "escape" from a VM after it's been compromised.  I say generally speaking because there has been a lot of research going into VM escape and exploits have been demonstrated that allow malware to escape from a VM onto it's host operating system.  

Anyways, back to VMs.  Like I said they are much more secure and can simply be wiped away and remade if malware or an attacker become embedded in it.  

CTFs are always attractive to those in the cybersecurity industry, on both sides of the aisle.  Generally you'll never be directly interacting with them, but its always best to be safe.

In addition, VMs give you the freedom of using tools that might not necessarily work well on your host OS.  A majority of the challenges presented in CTFs will be easier, or outright require you to use a Linux distribution.

## VirtualBox
VirtualBox is a free and open source Hypervisor that's ideal for personal or home use of VMs.  It's widely used, and very user friendly as well.  I'll list some alternatives below for those interested, but for the purposes of this I'll just be using Virtualbox.

### VirtualBox Alternatives
Personal/Home Use:
- VMWare Workstation Player:  VMWare Workstation is a very popular alternative to Virtualbox, though it is not open source as it is owned by the company VMWare.  With the companies acquisition by Broadcom, many businesses are migrating away from VMWare and towards cheaper and more user-friendly alternatives.
- VMWare Workstation Pro:  Similar to Workstation Player but it's paid and has some extra advanced features.

Servers/Business Use:
- ESXi:  ESXi is a server-based hypervisor also owned by VMWare.  Pricing for this has gone through the roof after Broadcom was introduced, but it's still widely used by very large businesses.
- ProxMox:  This is what I currently use at home.  Similar to ESXi it's installed on a server and will use that server's full resources to create and manage VMs.  It's free (unless you use the premium repositories) and open source, and is fairly user friendly.

### Installing VirtualBox
Ok, back to VirtualBox, lets get it installed.  The very first thing you'll want to do is enable virtualization in your Bios.  NOTE:  If you have a very old PC, it's possible your CPU will not support Virtualization.  In that case, your out of luck.  My suggestion would be to make a VM on a cloud provider and use that, I may write a guide for that later.

To enable Virtualization, you'll have to navigate to your systems Bios.  You can follow this guide or lookup a guide on your own, not going to go into detail on it:  https://bce.berkeley.edu/enabling-virtualization-in-your-pc-bios.html

Once Virtualization is enabled, we can finally get virtualbox installed:
1. Navigate here:  https://www.virtualbox.org/wiki/Downloads
2. Download the version that corresponds with your host operating system, see the screenshot below:

![image](https://github.com/noah344/CTF_Stuff/assets/17501232/c91d25b7-2d5d-4417-8495-117663a34284)

3. Go through the installer, you'll be kicked off your internet for a moment as it configures the virtual network interface.

4. Once it's all installed, your ready to make your first VM!

### Creating Your VM
The obvious first choice of VM when doing a CTF is Kali Linux.  Kali is well known as the most popular hacking/penetration testing distribution of Linux and it comes preloaded with a massive amount of different tools for you to use.

You can download a Kali Linux VM here:  https://www.kali.org/get-kali/#kali-virtual-machines

Make sure you grab the one appropriate for the hypervisor you are using.

Now open up virtualbox, you should be shown a screen similar to the below screenshot:
![image](https://github.com/noah344/CTF_Stuff/assets/17501232/fa9b5db8-c1e8-4bcb-9955-38dbeb1ed878)

Once downloaded, click on the green "Add" button in the top right, and navigate to the VM file you just downloaded.

The Kali Linux VM should pop up immediately on the left side as shown below:
![image](https://github.com/noah344/CTF_Stuff/assets/17501232/1c098e4b-3688-4bf1-91bd-429846d0e5a3)

You can edit the settings to give the VM more CPU power or more RAM, but I'm not going to get into that here.  Just double click the VM to power it up and your all set!