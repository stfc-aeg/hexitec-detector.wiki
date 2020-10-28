# The Hexitec 2x2 Deployment Guide
This guide outlines the details for deploying the system in terms of the fibre connections and network configuration requirement. The initial version will exclude the deeper details of configuring the network card on the PC itself.

## The required fibre-optic equipment

In order to connect up the PC and the fem board, the corresponding port on the fem and the PC needs to be fitted with a optical transceiver module at either end and connected together using a multimode fibre optic cable. These items were ordered from FS.com to connect the Data port on the PC with the Data port on the fem and similiarly the Control port together:

* 10m (33ft) MTP® Female 12 Fibres Type B Plenum (OFNP) OM4 50/125 Multimode Elite Trunk Cable
* Intel E40GQSFPSR Compatible 40GBASE-SR4 QSFP+ 850nm 150m MTP/MPO DOM Optical Transceiver Module

## Connecting the fibre-optic cables to the PC

TBA

## Connecting the fibre-optic cables to the fem

With the supporting PCBs connected to the FEM, it can only lie comfortably on one side. In this orientation, the topmost port and fitted transceiver is the Control path. The bottom port is the Data path. The fibre-optic cables are labelled Data and Control respectively at both ends.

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

### Configuring Addresses in the FEM

Setting the correct MAC addresses within the FEM(s) are crucial, otherwise any packets sent by a FEM will be discarded at the network layer by the receiving PC(s). The ambition is to make this configurable using Python scripting in the same way that it's possible in the QemII project. The hardware register values for the Data MAC addresses look as follows:

    0x00000000 = 00000062		# FEM MAC [MSB]
    0x00000001 = 699c0400		# PC MAC [MSB], FEM MAC [LSB]
    0x00000002 = acba60b4		# PC MAC [LSB]
    ...
    0x00000006 = 000a77b8		# PC IP [MSB], (77b8 unrelated)
    0x00000007 = 000a0204		# FEM IP [MSB], PC IP [LSB] 
    0x00000008 = d2f00104		# TX Port, FEM IP [LSB]
    0x00000009 = 0008d3f0		# RX Port

Registers 0x00000000 through 0x00000002 configure the FEM and PC MAC adresses, in reverse double hex order. To illustrate this, the FEM's 62:00:00:00:00:04 becomes xxxx0400 (matches half of 0x00000001) and  00000063 (0x00000000). The PC's 9c:69:b4:60:ba:ac becomes acba60b4 (0x00000002) and 699cxxx (0x00000001). The order in all of the registers is Least to Most. Whereas the same information on Linux is generally presented in the order of Most to Least, such as the output of the `ifconfig` command below. The PC IP address (10.0.4.2, hex: 0a.00.04.02) becomes 000a (half of 0x00000006) and 0204 (half of 0x00000007).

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
