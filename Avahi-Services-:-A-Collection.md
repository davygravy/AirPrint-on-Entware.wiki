Service files: 

CUPS Admin Webif:  CUPS-admin-Webif.service

      <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
      <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
      <service-group>
      <name replace-wildcards="yes">CUPS Webif@Airport-3205</name>
      <service>
      <type>_http._tcp</type>
      <port>631</port>
      </service>
      </service-group>`

p910nd Printer:  p910nd.service

     <service-group>
     <name replace-wildcards="yes">DumperJet@Airport-3205:9100</name>
     <service protocol="any">
     <type>_pdl-datastream._tcp</type>
     <port>9100</port>
     <txt-record>product=(HP LaserJet 1200 series)</txt-record>
     </service>
     </service-group>

ssh:  ssh.service

     <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
     <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
     <service-group>
     <name replace-wildcards="yes">%h</name>
       <service>
         <type>_ssh._tcp</type>
         <port>22</port>
       </service>
     </service-group> 


TomatoUSB Webif:

     <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
     <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
     <service-group>
     <name replace-wildcards="yes">TomatoUSB Webif@Airport-3205</name>
     <service>
     <type>_http._tcp</type>
     <port>80</port>
     </service>
     </service-group>
