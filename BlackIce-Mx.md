Welcome to the BlackEdge wiki!

### myStorm BlackIce Mx
BlackIce Mx is an OpenSource Hardware FPGA development board sporting a massive 56 PIOs via Pmods/MixMods in addition to SPI, I2C/CAN and Uart connectivity over a 26 Pin Rpi like header. It has an onboard Arm Cortex M7 216Mhz microcontroller and a 144 pin Ice40 FPGA with 3520 logic cells (7680 cells with Yosys), 80Kb (128K-Yosys) internal block RAM and 16Mb external SDRAM.

### Why we made BlackIce?
As makers, we fell in love with IceStorm opensource Verilog toolchain back in 2015 and wanted to create a best of class independent opensource hardware development board to fully use the IceStorm FPGA toolkit including Clifford Wolf's amazing [YOSYS](http://www.clifford.at/yosys/). You can read some of the myStorm [history](https://folknologylabs.wordpress.com/2016/08/28/a-storm-in-the-making/) and [background](https://folknologylabs.wordpress.com/2016/08/03/storm-in-a-pint-pot/) from it's [debut at OSHCAMP 2016](https://mystorm.uk/storm-surge-mystorm-debuts-at-oshcamp-2016/) throuugh to it's [latest](https://forum.mystorm.uk/t/new-product-blackice-mx/551/17) incarnation in 2019. BlackIce is a leader in its class for opensource FPGA hardware, it's IO capabilities exceed other Ice40 dev boards. It has been refined through 5 generations and has been proven in applications and deployment spanning over 3 years, it's got some real pedigree!

### What makes BlackIce special?
BlackIce Mx provides maximum [PMODs](https://folknologylabs.wordpress.com/2016/08/08/the-storm-expands/) (peripheral modules) and [MixMod](https://forum.mystorm.uk/t/blackedge-my-and-mixed-signal-interfacing-support/530) (Mixed signal modules) for building hardware add-ons and applications, way more than the competing Ice40 development kits. It is also completely OpenSource hardware making it easy for others to build on top of its design, especially when combined with the OpenSource IceStorm Verilog toolchain. Unlike some other microcontroller only development boards BlackIce Mx allows opensource hardware to be actually designed and synthesised using Verilog in addition to programming the onboard STM32F730 microcontroller using C/C++, This combination is very powerful for tackling challenging maker projects like robotics, Retro Games, RISC V designs, SOCs, IOT, motor control and embedded applications. Further, it can be connected too and programmed entirely from a Raspberry Pi computer to create even more powerful standalone embedded Linux solutions.

### BlackIce Mx Composite Modular design
BlackIce Mx is composed of 2 modular parts , the BlackIce Mx carrier and the [IceCore](https://github.com/folknology/IceCore) Processing unit. The  carrier handles all of the [MixMod/Pmod](https://forum.mystorm.uk/t/blackedge-my-and-mixed-signal-interfacing-support/530/13) interfacing and headers, whilst the Core module handles the FPGA, µC and memory along with high speed USB and digital video connections. This also allows the IceCore investment to be used with a diverse range of application specific carriers or those custom made by the community. Similarly new 'Cores' can allow one to upgrade the core capabilities whilst maintaining the Add-on investment in Pmods and Mixmods.

#### IceCore specific
* Ice40 HX4K - 4K Luts (8K for Yosy), 80/(128)Kbits BRAM, 2 PLLs, NVCM
* 16Mbit SDRAM 16 bits wide (143Mhz)
* 16Mbit Flash QSPI/SPI (100Mhz)
* 56 General purpose IOs, SPI, Uart, I2C/Can
* Stm32F730 216Mhz, 256KB Ram, 64KB Flash
* Triple 2.5MSPS ADCs (interleaved to 7.2MSPS)
* Dedicated Programming and debug USB 2.0FS
* Uart/Application specific USB2.0FS
* Digital video connector
* SDCard connector
* 4 Coloured Status LEDs
* 4 Coloured User LEDs
* 2 User buttons, 1 Mode/Boot button

#### Carrier specific
* 3 MixMods (including 6 double Pmods) each supporting 16 GPIO and 5 Analogue inputs.
* RPI header similar to BlackIce II - I2C, Uart, SPI, SWIO debugging connector

### BlackIce Mx Options
BlackIce Mx comes with a number of useful starter Mixmod options that can be selected as required:

* Breadboard MixMod - Enables PIOs and power to be plugged directly into the breadboard.
* Prototype Mixmod - Enables small prototypes to be soldered together with conveniently exposed PIOs.
* Test Mixmod - Extends the MixMod socket to enable testing oif the pins via convenient 0.1" headers of MixMod undertest.

MixMod sockets have backward support for Pmods so you can use existing or new Pmods with BlackIce Mx.

### Further information
You can join us at the [Mystorm forum](https://forum.mystorm.uk) and ask a question or talk to other BlackIce owners and participants, we would love to hear your plans and ideas for BlackIce. [Getting started with IceCore](https://github.com/folknology/IceCore/wiki/IceCore-Getting-Started) the core part of BlackIce Mx will get you up and running, you can find some [examples](https://github.com/folknology/IceCore/tree/master/Examples) and basic project files to get you started in our [BlackIce Mx repository](https://github.com/folknology/BlackIceMx) and [IceCore Repository](https://github.com/folknology/IceCore), in addition, our official [myStorm blog](https://mystorm.uk/) can keep you up to date with any current and new products.