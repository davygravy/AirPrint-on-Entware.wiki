If advertising services via Bonjour or Avahi worries you, then don't use these... just move along, folks... nothing to see here.  I do use them in some environments, as long as I don't have security concerns.

Service files: (these live at `/opt/etc/avahi/services`)

CUPS Admin Webif:  `CUPS-admin-Webif.service`

    <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
    <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
    <service-group>
       <name replace-wildcards="yes">CUPS Webif@%h</name>
       <service>
         <type>_http._tcp</type>
         <port>631</port>
       </service>
    </service-group>

p910nd Printer:  `p910nd.service`

     <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
     <!DOCTYPE service-group SYSTEM "avahi-service.dtd">    
     <service-group>
     <name replace-wildcards="yes">HPC4480@%h:9100</name>
       <service protocol="any">
          <type>_pdl-datastream._tcp</type>
          <port>9100</port>
          <txt-record>product=(HP Photosmart C4400 series)</txt-record>
       </service>
    </service-group>



ssh:  `ssh.service`

     <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
     <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
     <service-group>
     <name replace-wildcards="yes">%h</name>
       <service>
         <type>_ssh._tcp</type>
         <port>22</port>
       </service>
     </service-group> 


TomatoUSB Webif: `TomatoUSB-admin.service`

    <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
    <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
    <service-group>
        <name replace-wildcards="yes">TomatoUSB Webif@Airport-3205</name>
        <service>
           <type>_http._tcp</type>
           <port>80</port>
        </service>
     </service-group>


AirPrint on HP LaserJet 1200 (DumpsterJet) :  `AirPrint-HP-LaserJet-1200.service` 

     <?xml version='1.0' encoding='UTF-8'?>
     <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
     <service-group>
       <name replace-wildcards="yes">AirPrint HP-LaserJet-1200 @ %h</name>
       <service>
         <type>_ipp._tcp</type>
         <subtype>_universal._sub._ipp._tcp</subtype>
         <port>631</port>
         <txt-record>txtvers=1</txt-record>
         <txt-record>qtotal=1</txt-record>
         <txt-record>Transparent=T</txt-record>
         <txt-record>URF=none</txt-record>
         <txt-record>rp=printers/HP-LaserJet-1200</txt-record>
         <txt-record>note=DumpsterJet</txt-record>
         <txt-record>product=(GPL Ghostscript)</txt-record>
         <txt-record>printer-state=3</txt-record>
         <txt-record>printer-type=0x80901c</txt-record>
         <txt-record>pdl=application/octet-stream,application/pdf,application/postscript,image/gif,image/jpeg,image/png,image/tiff,image/urf,text/html,text/plain,application/vnd.cups-banner,application/vnd.cups-command,application/vnd.cups-pdf,application/vnd.cups-postscript</txt-record>
       </service>
     </service-group>


sftp:  `sftp-ssh.service` 

     <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
     <service-group>
       <name replace-wildcards="yes">%h</name>
       <service>
         <type>_sftp-ssh._tcp</type>
         <port>22</port>
       </service>
     </service-group>
