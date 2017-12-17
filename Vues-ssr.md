# https://github.com/farnetani/vue-server-render

<https://vuejsdevelopers.com/2017/12/11/vue-ssr-router/?jsdojo_id=udemy_sgd&utm_medium=1022582&utm_content=educational&utm_campaign=2017-12-17&utm_source=email-sendgrid&utm_term=11126300&utm_medium=1022582>

# github
<https://github.com/SantiagoGdaR/vue-server-render>

# Google pagesspeed
<https://developers.google.com/speed/pagespeed/insights/?hl=pt-br&url=http%3A%2F%2Fsite.fitaadesivapersonalizada.com.br%2F>

Habilitar o gzip no nginx : ver aqui no wiki um exemplo de arquivo de configuração do nginx

```
  location ~*  \.(jpg|jpeg|png|gif|ico|css|js)$ {
   expires 365d;
  }
```
# gzip.conf

```
gzip on;
gzip_proxied any;
#gzip_types text/plain text/xml text/css application/x-javascript;
gzip_types text/plain text/xml text/css application/x-javascript text/javascript application/xml+rss;
gzip_vary on;
gzip_disable "MSIE [1-6]\.(?!.*SV1)";
```

# https://developers.google.com/speed/docs/insights/EnableCompression

# Arquivo default do nginx 
<https://github.com/farnetani/boilerplate-vuejs/wiki/Arquivo-de-configura%C3%A7%C3%A3o-default-do-nginx---orcamento-interativo>