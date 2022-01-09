# First stage - choosing hardware platform, installing OS

Before you start installing anything, you need to choose the best [hardware platform](Recommended-hardware) for your particular needs - this choice determines both possible operating systems, and installation method:

- Raspberry Pi and Raspbian (currently renamed to [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/)) or [Ubuntu for Raspberry Pi](https://ubuntu.com/download/raspberry-pi) - download OS image, write it to MicroSD memory card, mount the first partition and [create empty file named "ssh"](https://linuxize.com/post/how-to-enable-ssh-on-raspberry-pi/) (without any extension)
- NanoPi ([NEO2](https://download.friendlyarm.com/nanopineo2) and [NEO3](https://download.friendlyarm.com/nanopineo3)) - download Ubuntu FriendlyElec image, write it to MicroSD memory card, and it's ready for work
- ordinary desktop computer or laptop - [Debian](https://www.debian.org/distrib/), [Ubuntu](https://ubuntu.com/download), [Kali Linux](https://www.kali.org/get-kali/) or other Debian clone with [systemd version 229](https://lwn.net/Articles/676160/) or newer (released 2016+) - download chosen image, write it to CD/DVD or pen drive, and run the standard installer
- Macbook (including [M1 CPU](https://support.apple.com/en-us/HT211814)) - [Kali Linux](https://www.kali.org/get-kali/) (see below)

### Raspberry Pi - Raspbian or Ubuntu?

Choosing [Raspberry Pi](Recommended-hardware) platform, you have to choose between Raspbian and Ubuntu. Differences:

- Raspbian (32-bit only) - it's a clone of Debian, heavily modified for Raspberry Pi, with lots of additional tools, preconfigured to work in graphical mode
- Raspberry Pi OS ([64-bit Raspbian](https://pimylifeup.com/raspberry-pi-64-bit/)) - rather stay away from this version (as for December 2021) because of many small problems waiting to be fixed
- Ubuntu 20.04 for Raspberry Pi - available in both 32-bit and 64-bit versions, only for Raspberry Pi 4 - its potential advantage is better compatibility with standard Ubuntu Server, and newer software versions (comparing to Debian/Raspbian)

### 32-bit or 64-bit OS?

If your chosen hardware has 3 GB RAM or less, we advise that you choose [32-bit version](https://www.lubby.org/ebooks/memory/32bit.htm) (if you have 32-bit and 64-bit version to choose). Also, if you choosed specialized hardware like Raspberry Pi, it is better to use a specialized distribution (eg. Raspbian), with dedicated kernel version and additional userland tools, than generic Ubuntu for ARM.

### Kali Linux - full installation or Live USB Persistence mode?

If you choose Kali Linux, you have 2 options:

1. Download [install image](https://www.kali.org/get-kali/#kali-bare-metal) for your chosen hardware architecture, and install it as primary OS on your computer.

2. Download [live image](https://www.kali.org/get-kali/#kali-live) and do everything just like in [stage 2 of Drive Badger installation](https://github.com/drivebadger/drivebadger/wiki/Installing#second-stage-installing-kali-linux):
   - write it to USB drive
   - create the third, [encrypted persistent partition](https://www.kali.org/docs/usb/usb-persistence/) on that drive
   - each time boot the computer from this drive in Live USB Encrypted Persistence mode

The second option gives you additional capabilities: Kali Linux works exactly the same as it would be installed on your computer, allowing also to **encrypt the target partition** (which is not possible on Raspberry Pi).

On the other hand, booting Kali Linux in this mode (even without encryption) requires having a screen and keyboard, to manually choose 4th or 5th option at each boot. So this mode is suitable mainly for laptops.


# Second stage - installing and configuring Mobile Badger

1. Open the terminal, execute `sudo su -` to become root, and execute:

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
```

2. Now you need to clone all chosen Drive Badger [configuration repositories](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories) and [hook repositories](https://github.com/drivebadger/drivebadger/wiki/Hook-repositories) into respectively `/opt/drivebadger/config` and `/opt/drivebadger/hooks` directories:

- this includes also your own (or 3rd party) repositories outside [github.com/drivebadger](https://github.com/drivebadger) namespace
- for Github private repositories, see scripts inside `/opt/drivebadger/internal/git` directory - you can use them to setup deployment keys, to update everything using `/opt/drivebadger/update.sh` script next time
- you can also use SVN repositories
- you can also manually create subdirectories there

3. Make sure that you cloned everything that you want to use (see our [reference install script](Install-script) as checklist). Then execute:

`cd /opt/drivebadger/setup/mobile && ./install.sh`

This will:

- install all required external components
- "arm" your computer by enabling custom rules that intercept events of plugging in USB devices
