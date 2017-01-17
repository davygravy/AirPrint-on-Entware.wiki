This information is take from http://www.dd-wrt.com/phpBB2/viewtopic.php?p=953657 and from an issue posted in Entware-ng.

Due to some bugs in TomatoUSB, and also due to the lack of the usual 'user' structure, I had to add the following to my startup script.  On TomatoUSB, could be in the Admin>Scripts section, or in the USB: Run Before Mounting section:

    sed -i -e '/^root:/s/:0:0:99999:7:0:0:$/:17048:0:99999:7:::/' /etc/shadow
    echo "nogroup:x:114:nobody" >> /etc/group
    echo "nobody:*:114:114:avahi:/opt/sbin/avahi-daemon:/bin/false" >> /etc/passwd

The first line is for CUPS to be able to function, and the next two lines are for an avahi user.  Keep in mind this varies from firmware to firmware.  

Note that Optware required a different user to be added.

YMMV, google and research for your own solution, if needed.  If you need a more secure solution, find it and implement it.