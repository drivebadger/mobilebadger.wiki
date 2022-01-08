[Mobile Badger](https://github.com/drivebadger/drivebadger/wiki/Mobile-Badger) was tested on the following hardware and operating systems:

| Class   | Internal device model   | Name          | OS version | Comments  |
| ------- | ----------------------- | ------------- | ---------- | --------- |
| phone | A1778 | Apple iPhone 7 | iOS 14.7.1 | iOS 14-only, see below |
|  | XT1955-4 | Motorola G7 Power | Android 10 | |
|  | XT2129-2 | Motorola G30 | Android 11 | |
|  | MEG7 | Xiaomi Redmi 5 Plus | Android 8.1 | |
|  | | Microsoft Lumia 640 XL Dual SIM | Windows Phone 8.1 Update 2 | MTP-only |
|  | | Microsoft Lumia 650 Dual SIM | Windows 10 Mobile (version 1607) | MTP-only |
|  | | Nokia 6220 Classic (2008) | Symbian 9.3 | PTP-only, problem with model identification, but works |
| tablet | GT-P7100 | Samsung Galaxy Tab 10.1v (2011) | Android 4.0.4 | |
|  | SM-T590 | Samsung Galaxy Tab A (2018, 10.5) | Android 10 | bug: often goes into PTP mode instead of MTP |
| photo camera | | Nikon P900 | | PTP-only |
|  | YAS.1616.INT | XiaoYi Yi Action 4K |  | MSC-only |

# Incompatible systems

| Class   | Internal device model   | Name          | OS version | Comments  |
| ------- | ----------------------- | ------------- | ---------- | --------- |
| phone | A1778 | Apple iPhone 7 | iOS 13.1-13.2.2 | PTP manifest is read properly, but then photo transfer fails |
|  |  | BlackBerry PlayBook | BlackBerry PlayBook OS (QNX) 2.1.0.1917 | identifies as MTP device, but is not compatible with current kernels |
|  | SQN100-3 | BlackBerry Q10 | BlackBerry 10 OS (10.3.3) | MSC not compatible with current kernels |
|  | STL100-1 | BlackBerry Z10 | BlackBerry 10 OS (10.3.2) | MSC not compatible with current kernels |
|  | GT-S6500D | Samsung Galaxy Mini 2 | Android 2.3.6 | custom software required |
|  | LT26i | Sony XPeria S | Android 4.1.2 | MTP/PTP not working, custom software required |
