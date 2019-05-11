# Apache Reverse Proxy on Windows
## Description
The following explains how to setup an Apache Reverse Proxy Server on a Windows machine running RocketMap.
RocketMap runs on port 5000.  The configuration has Apache accepting requests on port 8081 and then passing them on to RocketMap on port 5000 on the same server.  Apache has password protected the RocketMap site with a single user named "rmuser".

## Instructions
Example is for a server with IP 192.168.1.10, port 8081 and user rmuser.  Insert your IP, port and desired username.
1. Install Apache 2.4 on Windows using files from here: https://www.apachehaus.com/cgi-bin/download.plx   If there are prerequisites needed, install them.
2. Install in the default directory C:\Apache24
3. Edit the Apache httpd.conf file in Notepad++.  
* The Listen line should be changed to this "Listen 192.168.1.10:8081

The following lines should be "un-commented" by removing the #.

LoadModule headers_module modules/mod_headers.so
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_connect_module modules/mod_proxy_connect.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule vhost_alias_module modules/mod_vhost_alias.so
Include conf/extra/httpd-vhosts.conf

ServerName 192.168.1.5:8081



     <VirtualHost *:8081>
        ServerName bloodbeard.com
        ErrorLog "logs/example.com-error.log"
        CustomLog "logs/example.com-access.log" common
        ProxyRequests Off
        ProxyPreserveHost On
        <Location />
            AuthType Basic
            AuthName "Restricted Files"
            AuthUserFile htdocs/.htpasswd
            Require user rmuser
            ProxyPass http://localhost:5000/
            ProxyPassReverse http://localhost:5000/
        </Location>
     </VirtualHost>