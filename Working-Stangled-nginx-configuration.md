Using the strangler pattern before the databrowser views worked required the following nginx configuration:

```
server {
	server_name staging.datacommon.mapc.org;

	passenger_enabled on;
	passenger_app_env staging;

  location /browser/datasets {
    root /var/www/databrowser/browser;
    rewrite ^(.+)$ /index.html break;
  }

  location /browser/assets {
    root /var/www/databrowser;
  }

  location / {
    root /var/www/datacommon/current/public;
  }

  listen [::]:443 http2 ssl; # managed by Certbot
  listen 443 http2 ssl; # managed by Certbot
  ssl_certificate /etc/letsencrypt/live/staging.datacommon.mapc.org/fullchain.pem; # managed by Certbot
  ssl_certificate_key /etc/letsencrypt/live/staging.datacommon.mapc.org/privkey.pem; # managed by Certbot
  include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
  ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}
```

live.mapc.org server configuration was:
```
server {
	server_name datacommon.mapc.org;

	passenger_enabled on;
	passenger_app_env production;

  # include snippets/ngx-http-gzip.conf;

	location ~* ^\/browser$ {
    		rewrite ^\/browser$ browser/ permanent;
 	}

	location /browser {
		root /var/www/databrowser;
		try_files $uri /browser/index.html;
	}

	location / {
		root /var/www/datacommon/current/public;
	}

	location /profile {
		root /var/www/datacommon/current/public;
		try_files $uri /index.html;
	}
```