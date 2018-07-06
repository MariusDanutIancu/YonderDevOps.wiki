0) Set selinux to permisive
```console
setenforce 0
getenforce
```

1) Install an editor: 
```console
yum install -y vim
```

2) (OPT)Install nginx: 
```console
yum install -y epel-release
yum -y install nginx
```

3) Start nginx:
```console
systemctl start nginx
systemctl enable nginx
```

4) Configure NGINX to serve for your domain
```console
mkdir -p /var/www/yonder_devops.com/public_html
```

5) Create an index file
```console
vim /var/www/yonder_devops.com/public_html/index.html
```

6) Add rights
```console
chmod 755 /var/www/yonder_devops.com/public_html
```

7) Configure nginx to recognize server blocks
```console
mkdir /etc/nginx/sites-available
mkdir /etc/nginx/sites-enabled
```

8) Tell nginx where to look for server blocks
```console
vim /etc/nginx/nginx.conf
```
* add following lines to the end of http{} block
```bash
include /etc/nginx/sites-enabled/*.conf;
server_names_hash_bucket_size 64;
```
* remove everything from include /etc/nginx/conf.d/*.conf to the new added lines

9) Create a file for the server block of your domain
```console
vim /etc/nginx/sites-available/yonder_devops.com.conf
```

```nginx
server {
   	listen 10.143.20.2:80;
   	server_name yonder_devops.com www.yonder_devops.com;

   	location / {
      	        root /var/www/yonder_devops.com/public_html;
      		index index.html index.htm;
      		try_files $uri $uri/ =404;
   	}

   	error_page 500 502 503 504 /50x.html;
   		
   	location = /50x.html {
      		root html;
   	}
}
```

10) Create a symbolic link between sites-available and sites-enabled
```console
ln -s /etc/nginx/sites-available/yonder_devops.com.conf /etc/nginx/sites-enabled/yourdomain.com.conf
```
11) Restart nginx
```console
systemctl restart nginx
```

12) Test in host browser at http://10.143.20.2/

---

13) Create certificate directory
```console
mkdir -p /etc/nginx/ssl/theos.in
```

14) Move to certificate directory
```console
cd /etc/nginx/ssl/theos.in
```

15) Create ssl private key
```console
openssl genrsa -des3 -out self-ssl.key -passout pass:marius 2048
```

16) Create a certificate signing request (CSR)
```console
openssl req -new -key self-ssl.key -out self-ssl.csr -passin pass:marius -subj "/C=RO/ST=Iasi/L=Iasi/O=Yonder/OU=Devops/CN=yonder_devops.com"
```

17) Remove passphrase for nginx
```console
cp -v self-ssl.{key,original}
openssl rsa -in self-ssl.original -out self-ssl.key -passin pass:marius
rm -v self-ssl.original
```

18) Create certificate
```console
openssl x509 -req -days 365 -in self-ssl.csr -signkey self-ssl.key -out self-ssl.crt
```

19) Change directory to:
```console
cd /etc/nginx/
```

20) Add a new server block in nginx config
```console
vim /etc/nginx/sites-enabled/yonder_devops.com.conf
```
```nginx
server {
                listen 10.143.20.2:443 ssl http2;
                server_name yonder_devops.com www.yonder_devops.com;

                ssl_certificate      /etc/nginx/ssl/theos.in/self-ssl.crt;
                ssl_certificate_key  /etc/nginx/ssl/theos.in/self-ssl.key;
                ssl_session_cache shared:SSL:20m;
                ssl_session_timeout 180m;
                ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
                ssl_prefer_server_ciphers on;
                ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DHE+AES128:!ADH:!AECDH:!MD5;

                location / {
                         root /var/www/yonder_devops.com/public_html;
                         index index.html index.htm;
                         try_files $uri $uri/ =404;
                }

                error_page 500 502 503 504 /50x.html;
                location = /50x.html {
                         root html;
                }
}
```

21) Restart nginx
```console
systemctl restart nginx
```

22) Open TCP HTTPS port # 443
```console
iptables -A INPUT -m state --state NEW -p tcp --dport 443 -j ACCEPT
```

23) Disable chrome cache: F12 > network > disable cache

24) Test in host browser at https://10.143.20.2/

---

25) To redirect http to https edit
```console
vim /etc/nginx/sites-enabled/yonder_devops.com.conf
```
```nginx
server {
                listen 10.143.20.2:80;
                server_name yonder_devops.com www.yonder_devops.com;

                # redirect
               return 301 https://$server_name$request_uri;
}

server {
	        listen 10.143.20.2:443 ssl http2;
	        server_name yonder_devops.com www.yonder_devops.com;

	        ssl_certificate      /etc/nginx/ssl/theos.in/self-ssl.crt;
	        ssl_certificate_key  /etc/nginx/ssl/theos.in/self-ssl.key;
                ssl_session_cache shared:SSL:20m;
                ssl_session_timeout 180m;
                ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
                ssl_prefer_server_ciphers on;
                ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DHE+AES128:!ADH:!AECDH:!MD5;


	        location / {
	                root /var/www/yonder_devops.com/public_html;
	                index index.html index.htm;
	                try_files $uri $uri/ =404;
	        }

	        error_page 500 502 503 504 /50x.html;
	        location = /50x.html {
	                root html;
	        }
}
```

26) Restart nginx
```console
systemctl restart nginx
```

27) Edit host /etc/hosts file and add
```
10.143.20.2	www.yonder_devops.com yonder_devops.com
```

28) Test in host browser at http://10.143.20.2/

---

29) Create a new directory
```console
mkdir -p /var/www/yonder_devops.com/public_html/stagiu
```

30) Copy index file
```console
cp /var/www/yonder_devops.com/public_html/index.html /var/www/yonder_devops.com/public_html/stagiu
```

31) Edit conf file and add a new location
```console
vim /etc/nginx/sites-enabled/yonder_devops.com.conf
```

```nginx
	server {
	        listen 10.143.20.2:80;
	        server_name yonder_devops.com www.yonder_devops.com;

	        # redirect
	        return 301 https://$server_name$request_uri;
	}

	server {
	        listen 10.143.20.2:443 ssl http2;
	        server_name yonder_devops.com www.yonder_devops.com;

	        ssl_certificate      /etc/nginx/ssl/theos.in/self-ssl.crt;
	        ssl_certificate_key  /etc/nginx/ssl/theos.in/self-ssl.key;
                ssl_session_cache shared:SSL:20m;
                ssl_session_timeout 180m;
                ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
                ssl_prefer_server_ciphers on;
                ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DHE+AES128:!ADH:!AECDH:!MD5;

	        location / {
	                root /var/www/yonder_devops.com/public_html;
	                index index.html index.htm;
	                try_files $uri $uri/ =404;
	        }

	        location /stagiu {
	                root /var/www/yonder_devops.com/public_html;
	                index index.html index.htm;
	                try_files $uri $uri/ =404;
	        }

	        error_page 500 502 503 504 /50x.html;
	        location = /50x.html {
	                root html;
	        }
	}
```

32) For reverse proxy edit conf
```console
vim /etc/nginx/sites-enabled/yonder_devops.com.conf
```
```nginx
server {
	listen 10.143.20.2:80;
	server_name yonder_devops.com www.yonder_devops.com;

	# redirect
	return 301 https://$server_name$request_uri;
}

server {
	listen 10.143.20.2:443 ssl http2;
	server_name yonder_devops.com www.yonder_devops.com;

	ssl_certificate /etc/nginx/ssl/theos.in/self-ssl.crt;
	ssl_certificate_key /etc/nginx/ssl/theos.in/self-ssl.key;
        ssl_session_cache shared:SSL:20m;
        ssl_session_timeout 180m;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DHE+AES128:!ADH:!AECDH:!MD5;

	location / {
	    root /var/www/yonder_devops.com/public_html;
	    index index.html index.htm;
	    try_files $uri $uri/ =404;
	}

	location /stagiu {
	    root /var/www/yonder_devops.com/public_html;
	    index index.html index.htm;
	    try_files $uri $uri/ =404;
	}

	location /go_intern {
    	    proxy_pass http://10.143.20.3:18080;
	}

	error_page 500 502 503 504 /50x.html;
	location = /50x.html {
	    root html;
	}
}
```

33) Restart nginx
```console
systemctl restart nginx
```

34) Test in host browser at http://10.143.20.2/stagiu

35) Accept chrome unsecure certificate

---

Others:
* https://www.godaddy.com/garage/how-to-install-and-configure-nginx-on-centos-7/
* https://wiki.centos.org/HowTos/SELinux
* https://www.cyberciti.biz/faq/nginx-self-signed-certificate-tutorial-on-centos-redhat-linux/
* https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx/
* https://bjornjohansen.no/optimizing-https-nginx