Recommended OpenAnnotate deployments will separate the application server load and/or support load balancing by utilizing multiple application servers to host OpenAnnotate, OpenContent, and any other application services. In order to support this type of configuration, a front server is recommended to deal with balancing incoming HTTP requests. Two popular front servers are Apache and nginx.

## Apache example

The below configuration assumes that Alfresco is running on port 8080 and an OpenAnnotate Tomcat server is running on port 8081.

- Navigate to `<Apache_home>/conf` and open up `httpd.conf`
- Find the line that has ServerRoot on it  
 - It should default to something like `ServerRoot "c:/Apache24"`
 - Change the ServerRoot to where you installed Apache
- Uncomment the following LoadModule lines:
 - `LoadModule proxy_module modules/mod_proxy.so`
 - `LoadModule proxy_http_module modules/mod_proxy_http.so`
 - `LoadModule rewrite_module modules/mod_rewrite.so`
- At the bottom of your httpd.conf add a VirtualHost and add all the needed ProxyPass and ProxPassReverses. See below for an example VirtualHosts.

- VirtualHost for just OA/OC
```
<VirtualHost *:80>
    ServerName localhost
    AllowEncodedSlashes On
 
    ErrorLog logs/APPLICATION_SERVER-error_log
    CustomLog logs/APPLICATION_SERVER-access_log common

    RewriteEngine on
    ProxyRequests On

    proxyPass /OpenContent http://localhost:<oc_port>/OpenContent
    ProxyPassReverse /OpenContent http://localhost:<oc_port>/OpenContent

    ProxyPass /OpenAnnotate http://localhost:8081/OpenAnnotate
    ProxyPassReverse /OpenAnnotate http://localhost:8081/OpenAnnotate

</VirtualHost>
```

- VirtualHost for OA,Alfresco,OC, and HPI (this is assuming OC is running within Alfresco also on port 8080)
```
<VirtualHost *:80>
    ServerName localhost
    AllowEncodedSlashes On
 
    ErrorLog logs/APPLICATION_SERVER-error_log
    CustomLog logs/APPLICATION_SERVER-access_log common
 
    # Optionally forward all root requests (ex. http://foo.com redirects to http://foo.com/hpi
    RewriteEngine on
    RewriteRule ^/$ /hpi [PT]

    ProxyRequests On
    proxyPass /OpenContent http://localhost:8080/OpenContent
    ProxyPassReverse /OpenContent http://localhost:8080/OpenContent

    ProxyPass /alfresco http://localhost:8080/alfresco
    ProxyPassReverse /alfresco http://localhost:8080/alfresco

    ProxyPass /share http://localhost:8080/share

    ProxyPass /hpi http://localhost:<hpi_port>
    ProxyPassReverse /hpi http://localhost:<hpi_port>

    ProxyPass /OpenAnnotate http://localhost:8081/OpenAnnotate
    ProxyPassReverse /OpenAnnotate http://localhost:8081/OpenAnnotate

</VirtualHost>
```

## nginx example

The below configuration assumes an Alfresco server running on port 8080 and an OpenAnnotate Tomcat server running on port 9080. The nginx server is configured to run on port 8888.

Important notes:

- On the proxy_pass configuration for the /alfresco/ location, the lack of a `/` following `http://127.0.0.1:8080` is important as this will allow the full URL to be redirected (including URL params).
- proxy_pass configurations should use fully qualified IPs instead of hostnames if you want to avoid IPv4 vs IPv6 resolving delays.

```
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout  65;

    server {
            listen                          8888;
            server_name                     dev-platform-proxy;

            set  $allowOriginSite *;

            gzip                            on;
            gzip_min_length                 1000;
            gzip_proxied                    expired no-cache no-store private auth;
            underscores_in_headers          on;
            proxy_pass_request_headers      on;
            proxy_pass_header  Set-Cookie;

            location /alfresco/ {
                proxy_pass  http://127.0.0.1:8080;
                proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
                proxy_redirect off;
                proxy_buffering off;
                proxy_set_header        Host            $host;
                proxy_set_header        X-Real-IP       $remote_addr;
                proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_pass_header  Set-Cookie;
            }

	    location /OpenAnnotate/ {
		proxy_pass http://127.0.0.1:9080/OpenAnnotate/;
		proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
		proxy_redirect off;
		proxy_buffering off;
		proxy_set_header	Host		$http_host;
		proxy_set_header	X-Real-IP	$remote_addr;
		proxy_set_header	X-Forwarded-For	$proxy_add_x_forwarded_for;
		proxy_pass_header  Set-Cookie;
		proxy_pass_request_headers	on;
	    }
    }
}
```