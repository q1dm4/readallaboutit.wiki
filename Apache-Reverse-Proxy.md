Apache Reverse Proxy on Windows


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