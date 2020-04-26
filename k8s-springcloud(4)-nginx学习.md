### 实现如下目标，参考如下的nginx配置：
#### 目标
  * 访问 D:/MyWebApps 下的静态文件
  * 静态文件已 gateway 开头的请求转发到 192.168.168.171:30578
  * 静态文件已 gatewayTest 开头的请求转发到 http://192.168.2.254:9998/
#### 配置

```

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {

	# app后台gateway
	upstream k8s {
	#    server k8s.centos.com;
	#	server 192.168.2.254:9998;
		server 192.168.168.171:30578;
	}
	# app后台gateway
	#upstream localMe {
	#	server 192.168.2.254:8889;
	#}
	
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;
	
	server {
        listen       9999;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # 禁止访问隐藏文件
		 
		# Deny all attempts to access hidden files such as .htaccess, .htpasswd, .DS_Store (Mac).
		# 请求的url过滤，正则匹配，~为区分大小写，~*为不区分大小写。
		location ~ /\. {
			deny all;
			access_log off;
			log_not_found off;
		}
    
		# 默认请求
		# static proxy
		location / {
			root   D:/MyWebApps;
			index  index.html index.htm;
			
			# 首先尝试将请求作为文件提供，然后作为目录，然后回退到显示 404。
			# try_files 指令将会按照给定它的参数列出顺序进行尝试，第一个被匹配的将会被使用。
			# try_files $uri $uri/ =404;
			
			#过期 30 天，静态文件不怎么更新，过期可以设大一点，
			#如果频繁更新，则可以设置得小一点。
			#expires 30d;
		}
    
		# backend server proxy
		location /ddd/ {
			proxy_pass http://192.168.2.254:8889/;
			proxy_set_header Host $http_host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			
		}
		
		# backend server proxy
		location /gatewayTest/ {
			proxy_pass http://192.168.2.254:9998/;
			proxy_set_header Host $http_host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			
		}
		
		location /gateway/ {
			proxy_pass http://k8s/;
			proxy_set_header Host $http_host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			
		}
		
		
    

		#error_page  404              /404.html;

		# redirect server error pages to the static page /50x.html
		#
		error_page   500 502 503 504  /50x.html;
		location = /50x.html {
			root   html;
		}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}

```

