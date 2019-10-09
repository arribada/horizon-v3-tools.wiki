## Installing VirtualBox on Windows

To configure and work with Arribada Horizon tags a Linux operating system is required. If you run a Windows-based machine you may want to install VirtualBox to enable you to run a Linux operating system as a virtual machine inside your Windows OS. This will enable you to connect Horizon tags over USB to configure and update them as necessary. 

Oracle VM VirtualBox is open source (GPL version 2) and is available to download from the [Oracle VM VirtualBox website](https://www.virtualbox.org/).

## Getting started

To install on Windows;

* Download VirtualBox [Windows hosts](https://www.virtualbox.org/wiki/Downloads).
* In addition, download the [Oracle VM VirtualBox Extension Pack](https://download.virtualbox.org/virtualbox/6.0.12/Oracle_VM_VirtualBox_Extension_Pack-6.0.12.vbox-extpack).
* After installing VirtualBox, [follow this guide](https://www.eltima.com/article/virtualbox-usb-passthrough/?gclid=Cj0KCQjwivbsBRDsARIsADyISJ_S_xW36rwvWU6UqbJUD_kIQ1UvTXsH5OchEIhQ99ptNaaXfcjQsWIaArHiEALw_wcB) to install the extension pack. The extension pack is required to enable USB passthrough, allowing the virtual machine to detect the Arribada Horizon tags plugged into your host computer.
* Install Ubuntu (Linux operating system) as a VirtualBox virtual machine by [following this installation guide](https://itsfoss.com/install-linux-in-virtualbox/)

Once you have booted your Ubuntu virtual machine, proceed to [setup the prerequisites](https://github.com/arribada/horizon-v3-tools/wiki/Prerequisites) to allow you to start using the Horizon Tools.
