![HP Prodesk 600 G3 DM](OC/Resources/Image/hp-prodesk-600-g3-dm.png)
# HP ProDesk 600 G3 DM 
## Ventura 13.2.1 (22D68)

## Configuration

| Specifications | Details                                          |
| ------------------- | ------------------------------------------- |
| Computer model      | HP Prodesk 600 G3 DM      					|
| Processor           | Intel(R) Core(TM) i7-7700T CPU @ 2.90GHz    |
| SMBIOS              | iMac18,1     |
| Graphics		      | Intel HD Graphics 630                   		|
| Sound Card          | Synaptics HD Audio                             |
| Ethernet		      | Intel I219-LM                      |
| WiFi		          | Realtek RTL8821CE                          	|
| RAM		          | 16GB DDR4 2400MHz (SO-DIMM)                	|
| Storage		      | LITEON 256GB SATA + Lenovo 1TB NVMe M.2    	|




## Improvements

- This version was prepared using OpenCore 0.8.8.
- Used SSDTTime Script to fix irq issues for sound and generate dsdt-hpet.aml 




## Working / Fixed

+ 睡眠/唤醒 - hibernation fixup
+ USB 供电
+ 声卡（仅测试了 DP 输出）
+ 有线网卡 Intel I219-LM
+ M.2 NVMe SSD
+ RTC 错误修复
+ 显卡加速 Intel HD Graphics 630

## Installation

 

[Bios Settings: /bios-settings](/bios-settings)


- Durning installation if you nead ethernet and is disconected use terminal to set proper media type. Script is located under /EFI/network_UP_script 


### Issues

+ Realtek RTL8821CE WiFi（macOS 下驱动困难）
+ 蓝牙待测试 
