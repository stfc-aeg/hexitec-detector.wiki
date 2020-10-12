Welcome to the hexitec-detector wiki!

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

TBA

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
