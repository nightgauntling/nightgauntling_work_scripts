# DHCP Lease Report

A small Python utility for parsing ISC DHCP lease files and printing a readable report of currently active leases.

## Purpose

This script was used to make DHCP lease information easier to read during troubleshooting and network verification work. It parses the DHCP lease database, selects active leases, sorts them by IP address, and prints a formatted table showing:

- IP address
- MAC address
- remaining lease time
- client hostname

## Background / Attribution

This project is based on an original script shared by Canadian Luke on Ask Ubuntu.

A later cleaned-up version was distributed by Cory Hilliard.

My contribution was adapting that version for practical use in my environment by:

- adding an easy Debian/Ubuntu vs CentOS file-path toggle
- improving the printed report formatting
- widening and aligning the hostname column for readability
- preserving attribution and documenting the environment-specific changes

## Features

- Parses ISC DHCP lease files
- Filters to active leases only
- Sorts active leases by IP address
- Displays readable tabular output
- Supports Debian/Ubuntu and CentOS-style lease file locations

## Supported lease file locations

Debian / Ubuntu:
`/var/lib/dhcp/dhcpd.leases`

CentOS:
`/var/lib/dhcpd/dhcpd.leases`

## Usage

Run with Python 3:

```bash
python3 dhcp_lease_report.py
