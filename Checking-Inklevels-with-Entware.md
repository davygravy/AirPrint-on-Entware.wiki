The binary 'ink' and accompanying library 'libinklevel' are both in Entware-ng.  They are handy for monitoring, obviously, the ink level on many printers.

Installing:

`opkg install ink`




Usage:

     root@myrouter:/opt/usr/bin# ink -v
     ink 0.5.3
     libinklevel 0.9.3
            
     root@myrouter:/opt/usr/bin#ink
     ink -p "usb" [-n <portnumber>] [-t <threshold>]
     ink -p "bjnp" | -b "bjnp://<printer.my.domain>" | -v

     'ink -p usb' Query first usb port printer
     'ink -p usb -n 1' Query second usb port printer
     'ink -p bjnp' Query first bjnp network printer
     'ink -b bjnp://printer.my.domain' Query bjnp network printer on printer.my.domain
     'ink -b bjnp://111.222.111.222' Query bjnp network printer on ip-address 111.222.111.222
     'ink -p usb -t 20' Only print ink levels less than or equal to 20%
     'ink -v' Show version information
    



Setting Up Cron-based "Low Ink" Messages via Email:

Here is a very basic script that I use to check the ink levels.  It works fine on my HP PSC C4480.  I expect another printer might require quite a bit of change, but it works great for me.  Simply set it up as a daily cron job (probably easiest/cleanest to use the Tomato Webif Schedule function for this).  **NOTE**: you'll need to install bc : `opkg install bc`

        
        #!/bin/sh
        
        ### inkminder script for checking & emailing ink level in printer
        ###
        
        
        ###  requires email setup with msmtp
        
        recipients="davesprintshop@gmail.com"
        sender="root@myrouter"
        
        emailtext=/tmp/email.txt
        bodytext=/tmp/body.txt
        statustext=/tmp/inkstatus.txt
        
        
        
        # initialize some text files and a warning flag
        echo "" > $emailtext
        echo "" > $bodytext
        echo "" > $statustext
        warning=0
        
        
        #determine the brand and model of printer
        printer=`( ink -p usb | head -3 | tail -1 )`
        
        # read all the lines of printer & ink level info > statustext file
        ink -p usb | tail -n+5 > $statustext
        
        
        
        #  read the status text file, line by line, getting the ink color and its percent full
        #  make a note of any low or empty cartridges to warn the user
        while read line; do 
            inkcolor=`(echo $line | cut -d ':' -f1)`
            percent=`(echo $line | cut -d ":" -f2) | sed -e 's/%//' | sed -e 's/[ \t]//' )`
            if [ $(echo " $percent > 30 " | bc -l) -eq 1 ]; then
                level="OK"
            elif [ $(echo " $percent < 5 " | bc -l) -eq 1 ]; then
                level="Empty"
                warning=1
            else
                level="Low"
                warning=1
            fi
            statusline="$inkcolor: $percent% - $level"
            echo $statusline >> $bodytext
        done < /tmp/inkstatus.txt
        
        
        #  Warn if the ink cartridge needs replacing
        if [ $warning -eq 1 ]; then
            summary="! Printer Ink =Low/Empty= !"
        else 
            summary="Printer Ink OK"
        fi
        
        
        # build the email text from heading and body
        echo "Date:" `date` > $emailtext
        echo "To: $recipients">> $emailtext
        echo "Subject:" $summary on $printer >> $emailtext
        echo "From: $sender" >> $emailtext
        echo "$summary on $printer " >> $emailtext
        echo "----------------------------------------------------------------------------------------" >> $emailtext
        cat $bodytext >> $emailtext  
        
        
        # mail out the report to the user
        msmtp -t < $emailtext
        
        # clean up text in /tmp
        rm $emailtext
        rm $bodytext
        rm $statustext
        
        return 0
        



