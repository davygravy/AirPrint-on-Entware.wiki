From http://www.dd-wrt.com/phpBB2/viewtopic.php?p=953657 ...

Due to some bugs in TomatoUSB, I had to add the following to my startup script.  On TomatoUSB, could be in the Admin>Scripts section, or in the USB: Run Before Mounting section:

    echo "netdev:x:1:" >> /tmp/etc/group 
    echo "avahi:x:2:" >> /tmp/etc/group 
    echo "avahi:x:2:2:avahi daemon:/opt/sbin/avahi-daemon:/bin/false" >> /tmp/etc/passwd
    sed -i -e '/^root:/s/:0:0:99999:7:0:0:$/:17048:0:99999:7:::/' /etc/shadow
    echo "nogroup:x:114:nobody" >> /etc/group
    echo "nobody:*:114:114:avahi:/opt/sbin/avahi-daemon:/bin/false" >> /etc/passwd

Keep in mind this varies from firmware to firmware.  

Also, remember Optware required a different user to be added.

YMMV, google and research for your own solution, if needed.