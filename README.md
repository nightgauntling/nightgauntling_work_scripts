# nightgauntling_work_scripts
Handy scripts for past or current work. Only parts that can be publicly shared. I collected these in a past work environment to provide options and documentation for troubleshooting for my team members that were less familiar with SSH and other tools. 

# python-dhcp-leases

Python script to get DHCP leases

The original script can be found here:
https://askubuntu.com/a/553387/1360030

I've changed a few things so it's a bit prettier and works with CentOS
If you want to change this code so it works with Debian-based systems,
you just need to change line 236 back to this:
myfile = open('/var/lib/dhcp/dhcpd.leases', 'r')

Proper thanks and credit goes to Canadian Luke for sharing the original scrpt.
