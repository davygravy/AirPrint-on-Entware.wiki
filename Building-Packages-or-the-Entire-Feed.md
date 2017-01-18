All the directions are basically the same as what is posted at the Entware-ng github wiki, except for some details that seemed different for me.

1.  Building a particular package
... details... path seemed different to what was posted...

2.  Creating symlink between packages and feeds ... 
... give example for the python-lxml package...

3.  Generating an Packages index file using the script as is did not work _completely_.  In particular, the libc ipkg was missing.  This turned out to be due to a change to the script from December 2016 <<reason unknown...maybe they are thinking of changing the installer.sh script for Entware-ng?>>.

Comment out the line that mentions libc, as below:
`	name="${pkg##*/}"
	name="${name%%_*}"
	[[ "$name" = "kernel" ]] && continue
#	[[ "$name" = "libc" ]] && continue
	echo "Generating index for package $pkg" >&2
	file_size=$(ls -l $pkg | awk '{print $5}')`

4.  Creating an 'installer' dir for opkg.conf (custom), installer.sh, rc.unslung, rc.func, profile, and opkg (binary).  If there is a script that does this already, I haven't found it.  I may have to come up with my own.