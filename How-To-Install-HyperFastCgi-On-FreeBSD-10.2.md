# Prerequisites
* FreeBSD 10.2.
* Mono.
* Mono-basic (optional).
* Libgdiplus (optional).
* Nginx.

# Step 1 — Prepare Your Server

## Update the Ports
    portsnap fetch extract update

## Install the Git
    cd /usr/ports/devel/git/
    make install

## Install the GCC 
Clang/LLVM is the system compiler on several platforms in FreeBSD 10.0 and later, and GCC is not installed by default.
    
    cd /usr/ports/lang/gcc5/
    make config install clean

## Add the alias GCC
    cd /usr/local/bin/gcc
    gcc-ar5*     gcc-nm5*     gcc-ranlib5* gcc5*        
    ln -s gcc5 gcc

## Install the Automake 
    cd /usr/ports/devel/automake/
    make config install clean

# Step 2 — Install the HyperFastCgi
    git clone https://github.com/xplicit/HyperFastCgi.git
    cd ./HyperFastCgi/
    ./autogen.sh --prefix=/usr/local
    gmake
    gmake install

## Test the HyperFastCgi 
    hyperfastcgi4 --version
    HyperFastCgi.exe 0.4.4.0
    (c) Sergey Zhukov

# Step 3 — Configure the HyperFastCgi

Edit the configuration file <code>./HyperFastCgi/samples/server.config</code>:
```xml
<configuration>
	<server type="HyperFastCgi.ApplicationServers.SimpleApplicationServer">
		<!-- Host factory defines how host will be created. SystemWebHostFactory creates host in AppDomain in standard ASP.NET way --> 
		<host-factory>HyperFastCgi.HostFactories.SystemWebHostFactory</host-factory>
		<!-- <threads> creates threads at startup. Value "0" means default value --> 
		<threads min-worker="40" max-worker="0" min-io="4" max-io="0" />
		<!--- Sets the application host root directory -->
		<!-- <root-dir>/usr/local/www/nginx</root-dir> -->
	</server>
	<listener type="HyperFastCgi.Listeners.NativeListener">
		<apphost-transport type="HyperFastCgi.Transports.NativeTransport">
			<multithreading>Single</multithreading>
		</apphost-transport>
	    <protocol>InterNetwork</protocol>
	    <address>127.0.0.1</address>
	    <port>9000</port>
	</listener>
    <apphost type="HyperFastCgi.AppHosts.AspNet.AspNetApplicationHost">
		<log level="Debug" write-to-console="true" />
		<add-trailing-slash>false</add-trailing-slash>
    </apphost>
    <web-applications>
    	<web-application>
    		<name>ApplicationServer</name>
    		<vhost>a1.domain.com</vhost>
    		<vport>443</vport>
    		<vpath>/</vpath>
    		<path>/usr/local/www/nginx/a1.domain.com</path>
    	</web-application>
    </web-applications>
</configuration>
```

# Step 4 — Configure the Nginx to Use our HyperFastCgi

    upstream fastcgi_backend {
      #server unix:/tmp/my-web-app.socket;
      server 127.0.0.1:9000;
      keepalive 32;
    }
    
    # HTTP server
    server {
            listen   80;
            listen [::]:80;
    
            server_name  a1.domain.com www.a1.domain.com;
            access_log   /var/log/nginx/a1.domain.com.access.log;
    
            # Redirect to https
            rewrite ^ https://a1.domain.com$request_uri? permanent; #301-redirect
    }
    
    
    # HTTPS server
    server {
    
            listen 443 ssl spdy;
    
            server_name  a1.domain.com www.a1.domain.com;
            access_log   /var/log/nginx/a1.domain.com.access.log;
    
    	location / {
    	    root /usr/local/www/nginx/a1.domain.com/;
    	    index index.aspx;
    	    fastcgi_index index.aspx;
    	    fastcgi_keep_conn on;
    	    fastcgi_pass fastcgi_backend;
    	    include /usr/local/etc/nginx/fastcgi_params;
    	}
    
    	… (ssl options)
    
    }

# Step 5 — Run the HyperFastCgi

    hyperfastcgi4 /config=/path/to/server.config /loglevels=All /printlog

More details [here](https://github.com/xplicit/HyperFastCgi#run).

# Appendix 1 Uninstall the HyperFastCgi
    cd ./HyperFastCgi/
    gmake uninstall