# Guide to using the hardware PTP support in the Raspberry Pi CM4 and CM5

The Raspberry Pi Compute Module 4 (CM4) and Compute Module 5 (CM5) have hardware support for the Precision Time Protocol (PTP). This repository was a guide to how to use this to provide an accurate source of time within your local network. Based on my experience with the approach in this repository, I developed [SatPulse](https://satpulse.net), which provides a much better solution. This guide accordingly now links mainly to pages on the SatPulse web site.

[!NOTE]
**New (November 2026):** I wrote a [blog post](https://satpulse.net/2026/11/29/limitations-in-the-ptp-support-on-the-raspberry-pi-cm4-cm5.html) listing all the problems in the PTP support on the CM4/CM5 and how to work around them.

Although the CM4/CM5 do not have an Ethernet jack, they do have an Ethernet PHY, meaning that Ethernet functionality requires only wiring up a jack. The PHY is the Broadcom [BCM54210PE](https://www.broadcom.com/products/ethernet-connectivity/phy-and-poe/copper/gigabit/bcm54210), which has support for PTP. Linux kernel support for this was added in 2022, as discussed in https://github.com/raspberrypi/linux/issues/4151. This support has now been merged into the mainline Linux kernel.

The PTP support involves the Ethernet PHY having its own clock, called the PTP hardware clock (PHC), and being able to use this clock to timestamp incoming and outgoing network packets. This enables the CM4/CM5 to make use of PTP, but it is not by itself particularly exciting: similar functionality is available on many NICs. The exciting part is that the CM4/CM5 provides a pin that allows the PHC to be synchronized with an external pulse per second (PPS) signal. When this pin is connected to the PPS output of a GPS receiver, the CM4/CM5 can provide a highly accurate source of time for PTP within a local area network. (As far as I know, the only other inexpensive, easy way to get this functionality is using an Intel i210-T1 PCIe card.) The CM4/CM5 can also generate a PPS signal from the PHC on this pin: this makes it possible to measure the accuracy of the PHC.

There's a useful introductory [blog](https://www.jeffgeerling.com/blog/2022/ptp-and-ieee-1588-hardware-timestamping-on-raspberry-pi-cm4) from Jeff Geerling and also a [video](https://www.youtube.com/watch?v=RvnG-ywF6_s).

### Hardware

* [parts needed to create a CM4/CM5-based computer](https://satpulse.net/hardware/cm-build.html)
* GPS hardware: [modules](https://satpulse.net/hardware/gnss-modules.html), [boards/cards](https://satpulse.net/hardware/gnss-boards.html), [enclosed receivers](https://satpulse.net/hardware/gnss-enclosed.html), [GNSSDOs](https://satpulse.net/hardware/gnssdos.html), [antennas](https://satpulse.net/hardware/antennas.html)
* [inexpensive network switches with PTP support](https://satpulse.net/hardware/switches.html)

### Setting up a time server

SatPulse has a [setup guide](https://satpulse.net/setup/index.html). Key stages are:

* [install and configure the operating system](https://satpulse.net/setup/rpi-os.html)
* [install SatPulse](https://satpulse.net/setup/satpulse-install.html)
* [verify the serial connection to the GPS](https://satpulse.net/setup/gps-serial.html)
* [configure and run satpulsed](https://satpulse.net/setup/satpulsed.html)
* [configure the GPS receiver](https://satpulse.net/setup/gps-config.html)
* [set up precision timing with a PHC](https://satpulse.net/setup/phc.html), which covers ptp4l and chrony

This guide described [setting up a time server using LinuxPTP's ts2phc program](ts2phc.md), but I now recommend using [SatPulse](https://satpulse.net/) instead.

### Other topics

* [how to verify the GPS serial and PPS connections using only standard Linux commands](verify-gps.md)
* [how to configure chrony to use PPS input and hardware timestamping](chrony.md)
* [how to set up a combined PTP/NTP client on a CM4/CM5](ptp-client.md)
* [how to use the PTP client on Windows 10/11 with a CM4/CM5-based PTP server](https://satpulse.net/howtos/ptp-windows.html)
* [how to measure time synchronization](https://satpulse.net/howtos/measure.html)
* [reversed-engineered documentation](https://github.com/jclark/bcm54210pe-ptp-re) on the hardware

## Results

This shows the results from using a TAPR TICC in interval mode with two CM4 PTP slaves 

- both slaves synchronized to a CM4 master using a u-blox RCB-F9T connected to a roof-mounted, dual-frequency antenna
- E2E, UDP IPv4 multicast (i.e. linuxptp default)
- all three machines connected to a FS IES3110-series switch (configured as transparent, one-step)
- TICC 10Mhz reference is a BG7TBL

![tdev-20221129](https://user-images.githubusercontent.com/499966/204719830-a2631c24-f9f0-4f81-bc41-e34bdd3bc6e9.png)
![mtie-20221129](https://user-images.githubusercontent.com/499966/204719880-3effc69f-ad6c-4d38-8f64-1ca5fad3a5b7.png)

## References

Fedora has great [docs](https://docs.fedoraproject.org/en-US/fedora/latest/system-administrators-guide/servers/Configuring_PTP_Using_ptp4l/) for PTP, although some details are different for Raspberry Pi OS, which is Debian-based.






