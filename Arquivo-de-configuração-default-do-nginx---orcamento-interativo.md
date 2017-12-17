```
upstream example-webpack {
  server 127.0.0.1:8081;
}

upstream example-backend {
  server 127.0.0.1:3000;
}

upstream site-webpack {
  server 127.0.0.1:8080;
}

server {
  listen 8081;
  server_name localhost;
  root /var/www/fk-orcamento-interativo/frontend_fortkol/dist;

  location / {
    try_files $uri $uri/ @rewrites;
  }

  location @rewrites {
    rewrite ^(.+)$ /index.html last;
  }
}

server {
  listen 80;
  server_name orcamento.fitaadesivapersonalizada.com.br;

  location / {
    proxy_set_header   Host            $http_host;
    proxy_set_header   X-Real-IP       $remote_addr;
    proxy_set_header   X-NginX-Proxy   true;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_http_version 1.1;
    proxy_redirect     off;
    proxy_buffering    off;
    proxy_pass         http://example-webpack;
  }
}

server {
  listen 80;
  server_name api.fitaadesivapersonalizada.com.br;

  location / {
    proxy_set_header   Host            $http_host;
    proxy_set_header   Upgrade         $http_upgrade;
    proxy_set_header   Connection      "upgrade";
    proxy_set_header   X-Real-IP       $remote_addr;
    proxy_set_header   X-NginX-Proxy   true;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_http_version 1.1;
    proxy_redirect     off;
    proxy_pass         http://example-backend;
  }
}

server {
  listen 80;
  server_name site.fitaadesivapersonalizada.com.br;

  location / {
    # root /var/www/site-novo-fortkol;
	
    proxy_set_header   Host            $http_host;
    proxy_set_header   X-Real-IP       $remote_addr;
    proxy_set_header   X-NginX-Proxy   true;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_http_version 1.1;
    proxy_redirect     off;
    proxy_buffering    off;
    proxy_pass         http://site-webpack;
  }

  location ~*  \.(jpg|jpeg|png|gif|ico|css|js)$ {
   expires 365d;
  }

}

```