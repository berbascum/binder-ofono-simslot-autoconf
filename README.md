# binder-ofono-simslot-autoconf
It's a bash script configured as systemd service.

## Introduction
The script checks for sim cards in slots 1 and 2.

Only single slot mode is implemented.
If only one of the slots has a sim card, the binder.conf
from /etc/ofono is reconfigured (if required).

The tool uses qmi and qrtr to determine the slots status.

Tested while development on a Xiaomi Poco X3 Pro - vayu.  

## Requirements
Install the required packages:
- apt-get install qrtr-tools libqmi-utils

## Repository sparse dir
To keep compatibility with the device adaptation packages, the source files are in a sparse dir tree.
