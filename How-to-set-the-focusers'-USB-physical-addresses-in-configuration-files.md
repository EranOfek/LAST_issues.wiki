Celestron focusers are connected to the computer via USB. The problem is that all focusers identify themselves on the computer with exactly the same properties, so that we cannot distinguish them. The solution found so far is to refer to them according to which USB socket the cable is plugged into. Each socket has an unique hardware address identifier. This is written in the focuser configuration file (e.g.  [`~/matlab/LAST/LAST_config/config/obs.focuser/obs.focuser.10_1_1.create.yml`](https://github.com/EranOfek/LAST_config/blob/mastrolindo/config/obs.focuser/obs.focuser.10_1_1.create.yml) for M10F1] in the key `PhysicalAddress`.

Given the USB-serial chip inside the focusers, these devices identify on the system as `/dev/ttyACM0`, `/dev/ttyACM1`, etc. The problem is that the number after `ACM` is variable and not related to the physical USB socket. Moreover, if a focuser disconnects and the system reconnects it, it may be linked to yet another ACM like `/dev/ttyACM2`.

## To identify the physical socket addresses:

### if you can unplug and replug cables
- connect one of the focuser only, then issue this command in a shell: 
```
udevadm info --name `ls /dev/ttyACM*` | grep ID_PATH=|cut -d= -f2
```
The result you get (e.g. `pci-0000:48:00.0-usb-0:2:1.0`) is the address you have to put in the corresponding focuser config file.

  - connect the second focuser, run the command again and get the address of the second focuser; write that in the second configuration file.

### if cables are already plugged and you can't change them

- confirm with the command above the actual addresses of the sockets used, and compare them to what currently in the configuratiion files
- if you are in doubt which is which (F1 or F2, F3 or F4), write _one_ of the two permutations in the two corresponding files. In 50% of the cases you'll be right.
- connect to the Unit in your favourite way, and operate one focuser. If you're in the vicinity of the telescope, you may identify the focuser moving by its noise
- if you are not at the observatory, your only chance is to wait for an observation night, point the telescopes at sky, take images. Move one of the two focusers of a small amount (say 50 ticks), and check if the focus of which of the two telescope images is affected. 

- if your permutation of the two addresses in the configuration files was the wrong one, swap them and recheck.
