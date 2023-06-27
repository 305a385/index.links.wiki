# NGINX

Install dependencies:

Debian: `# apt install nginx php-fpm git`

Arch: `# pacman -S nginx php-fpm git`

Clone repo: `$ git clone https://github.com/305a385/index.links/`

Remove default nginx site: `# rm /etc/nginx/sites-enabled/default`

Add nginx site: edit `/etc/nginx/sites-available/index.links`
```
server {
	listen	  80;
	server_name your.site;
	root /path/to/index.links;

	access_log /var/log/nginx/index.links-access.log;
	error_log  /var/log/nginx/index.links-error.log error;
	index index.php;

	location / {
	      try_files $uri $uri/ /index.php$is_args$args;
	}

	location ~ \.php$ {
	      fastcgi_split_path_info ^(.+\.php)(/.+)$;
	      fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	      fastcgi_index index.php;
	      include fastcgi.conf;
	}
}
```

enable site: `# ln -s /etc/nginx/sites-available/index.links /etc/nginx/sites-enabled/index.links`

enable services: `# systemctl enable --now php-fpm nginx`