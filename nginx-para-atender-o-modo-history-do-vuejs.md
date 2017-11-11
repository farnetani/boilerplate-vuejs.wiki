```
server {
  listen 80;
  listen [::]:80;
  root /var/www/vhosts/spa.vedovelli.com.br/httpdocs;
  index index.php index.html index.htm index.nginx-debian.html;
  server_name spa.vedovelli.com.br;
  location / {
    try_files $uri $uri/ /index.html;
  }

  location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php7.0-fpm.sock;
  }
}
```