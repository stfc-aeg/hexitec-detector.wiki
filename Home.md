# The Hexitec 2x2 Deployment Guide
This guide outlines the details for deploying the system in terms of the fibre connections and network configuration requirement. The initial version will exclude the deeper details of configuring the network card on the PC itself.

## The required fibre-optic equipment

In order to connect up the PC and the fem board, the corresponding port on the fem and the PC needs to be fitted with a optical transceiver module at either end and connected together using a multimode fibre optic cable. These items were ordered from FS.com to connect the Data port on the PC with the Data port on the fem and similiarly the Control port together:

* 10m (33ft) MTP® Female 12 Fibres Type B Plenum (OFNP) OM4 50/125 Multimode Elite Trunk Cable
* Intel E40GQSFPSR Compatible 40GBASE-SR4 QSFP+ 850nm 150m MTP/MPO DOM Optical Transceiver Module

## Connecting the fibre-optic cables to the PC

TBA

## Connecting the fibre-optic cables to the fem

TBA

## Configuring Network interface in Linux

This part is beyond the current scope of the guide

## Configuring network interface in the FEM

### Configuring IP addresses

Setting the IP addresses for the FEM is done using the Python software.
The configuration file (.cfg) fed to odin_server has a section for configuring the IP addresses for the FEM(s):

    [adapter.hexitec]
    module = hexitec.adapter.HexitecAdapter

    fem_0 =
        ip_addr = 192.168.0.122,
        port = 8070,
        id = 0,
        server_ctrl_ip = 10.0.2.2,
        camera_ctrl_ip = 10.0.2.1,
        server_data_ip = 10.0.4.2,
        camera_data_ip = 10.0.4.1

As is implied by the above section, this config file will set the IP addresses for both the PC and the FEM.

### Configuring MAC Addresses
**THE INFORMATION IN THIS SUBSECTION HAS BEEN SUPERSEDED BY THE NEW VERSION OF THE FIRMWARE - TO BE TESTED SHORTLY**

Setting the correct MAC addresses within the FEM(s) is crucial, otherwise any packets sent by a FEM will be discarded at the network layer by the receiving PC(s). The ambition is to make this configurable using Python scripting in the same way it is possible with the QemII project. But at the time of writing (October 2020) this can only be updated by recompiling the firmware project with the correct values. The hardware register values for the Control and Data MAC addresses look as follows:

    0xD2F00300, 
    0x00000062, 
    0x0102000a,       # FEM, Control IP address
    0xd3f0LSAA,       # Port, MAC [LSB]
    0xBBCCDDMS,       # MAC [MSB]
    0x0202000a
    0xD2f00400,
    0x00000062, 
    0x0104000a,       # FEM, Data IP address
    0xd3f0LS00,       # Port, MAC [LSB]
    0x112233MS,       # MAC [MSB]
    0x0204000a

Note that the values of the surrounding registers configure the PC interface. Also note the order in the registers is Least to Most, whereas the same information is generally presented in the order of Most to Least, such as the output of the `ifconfig` command below:

    NIC1: flags=4099<UP,BROADCAST,MULTICAST>  mtu 9216
    CTRL    inet 10.0.2.2  netmask 255.255.255.0  broadcast 10.0.2.255
            ether MS:DD:CC:BB:AA:LS  txqueuelen 1000  (Ethernet)
    
    NIC2: flags=4099<UP,BROADCAST,MULTICAST>  mtu 9216
    DATA    inet 10.0.4.2  netmask 255.255.255.0  broadcast 10.0.4.255
            ether MS:33:22:11:00:LS  txqueuelen 1000  (Ethernet)

## Configure network interfaces in the software

TBA

## Anything else?

TBA

***

**Something involved**
`here be code?`
* an unordered list
* continuing

1. an ordered list
2. continues

> here's a block quote




Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets. For example, if you want your link to display the text “GitHub”, you write [GitHub].

To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. (e.g., [GitHub](https://github.com/)). Relative paths are allowed in inline links.

To create a reference link, use two sets of square brackets. [[my internal link|internal-ref]] will link to the internal reference internal-ref.
