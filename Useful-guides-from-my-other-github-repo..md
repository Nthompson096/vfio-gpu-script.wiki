### Creating your rom

To create a rom you would need to download the following tools in a windows machine (dualboot), if you are dualbooting from windows be sure to create a backup with cloning software i personally use acronis but you can use clonezilla if that's a thing; just be sure you have an addtional hard drive around and that drive has enough space for all partitions.

1) Gpu-Z

[Download GPU-Z here](https://www.techpowerup.com/gpuz/)

click on what has been circled and click write to file, it will save it as a rom; be sure to save it to where arch has access to it otherwise you will have to create a mount point. For AMD users the process should be the same.

![SavingBios](https://user-images.githubusercontent.com/68661602/150429190-1fa45b23-c6b0-4a4b-9d32-ed4f98c453d8.png)

### Viewing VBios from arch

To view the vbios from arch you will simply need to install nvidia-settings for nvidia users, then on the GPU tab you will be able to view the vbios.

![FahGRWf](https://user-images.githubusercontent.com/68661602/150429338-c041e1c9-3f23-4bd8-ab5a-3570580a03bf.png)

then do some google-fu ``site:techpowerup.com  <vbios goes here>``
  
  Example ``site:techpowerup.com 86.04.99.00.06``

### AMD Users

[You would have to try this tool, haven't tried it because I do not have an AMD gpu; sorry.](https://andrealmeid.com/post/2020-05-01-vbios2/)
just simply follow the instructions on how to save the vbios in linux, do not write.

### Patching your ROM

***NOTICE FOR APT (ubuntu/debian) Users*** 
***Bless crashes and is NOT useable, for clearity sake you can just use [hexed.it](https://hexed.it/)***

1) [Go to this download link](https://www.techpowerup.com/vgabios/) and download the ROM of your ***exact*** GPU (or do some google-fu).

<img src=https://user-images.githubusercontent.com/77298458/144696258-5a424e34-236a-4e20-adf7-723068707712.png width="70%"/>

2) Once you have your rom downloaded, type in ``sudo pacman -S bless`` to download the hex editor to patch your rom.
  
3) Open your ROM with the Bless hex editor, and as muta says: "This is where the real arcane s#!% happens."
  
4) Press CTRL + F to search, and search for "VIDEO" as text.

<img src=https://user-images.githubusercontent.com/77298458/144696438-6e7afb3e-b808-4bc7-a0be-8683c046f445.png width="70%"/>

5) Then, delete everything before the "U.s" or "U.y" or whatever, and save your ROM as something simple (i.e: patch.rom).
  
<img src=https://user-images.githubusercontent.com/77298458/144696539-44ce50f6-c6fd-4d2d-9564-3be3fd663585.png width="70%"/>
 
6) Once your ROM has been patched, open your terminal in the folder which you have your ROM saved in, and type in <br/>

	   sudo mkdir /var/lib/libvirt/vbios/ && sudo mv <RENAME TO YOUR ROM>.rom /var/lib/libvirt/vbios

For Ubuntu/Debian Based it should be placed inside `/usr/share/vgabios/`, the config libvirt script for Ubuntu should create the dir for you if it doesn't exist, just place it there.

and make sure to rename <RENAME TO YOUR ROM> to what you named your ROM.
  
7) Then your ROM should be all patched and good to go!

### GPU

1) Add every PCI device which has to do with your graphics card to the VM.

<img src=https://user-images.githubusercontent.com/77298458/144713848-a7918b97-5e1c-4961-b9ec-a9fc1259d777.png width="70%"/>


  2) Pass through your audio device and your USB controller.
  
<img src=https://user-images.githubusercontent.com/77298458/144714016-bf504808-f7ff-4a2f-b533-540d596e794c.png width="70%"/>
  
  3) usb redirect any usb devices that are having issues, i would redirect your headset for headset users and the mouse.
  add hardware > usb host device > the desired device

 ### 4) USB redirect with evdev

[archwiki](https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF#Passing_keyboard/mouse_via_Evdev)

*USB Host Redirection example*
  
  <img src=https://user-images.githubusercontent.com/68661602/150458011-ba7da45d-dfd9-41fe-a7e4-901a2aa0c433.png width="70%"/>

  5) Remember the ROM we patched? Well we're gonna use it now. 

  6) Edit the XML of each passed through PCI device that has to do with your GPU and add the line 
  <br/> ``<rom file="/var/lib/libvirt/vbios/<ROMFILE>.rom"/>``. <br/>
  Make sure to rename ROMFILE to what you named your ROM.

<img src=https://user-images.githubusercontent.com/77298458/144714606-ac7d7cfe-b567-492a-a863-08557a58b5c8.png width="70%"/>

  7) Lastly, remove every spice/qxl device from your virtual machine
	Note: Only do this after getting the proper drivers from windows update, otherwise your GPU will not work inside the VM.

<img src=https://user-images.githubusercontent.com/77298458/144714841-974cdf8e-57ef-448f-ae2a-cd45809ddae2.png width="70%"/>

  8) If you are using an NVIDIA graphics card, add these lines to your XML overview.