# Nginx configuration
Production environment configuration is necessary to give an optimized support for the application, this section shows the configuration used for Reverse Proxy, Load Balancer and Cache of Nginx.

First a configuration must be created, this is called *railsApp* and is ubicated in nginx directory */etc/nginx/sites-enabled*.

```
upstream app{
  # Round-robin balancing
  # Puma sockets
  server unix:/home/user/BSAppBackend/shared/sockets/puma1.sock fail_timeout=0;
  server unix:/home/homeadmin/BSAppBackend/shared/sockets/puma2.sock fail_timeout=0;
}

# Server configuration
server {
  listen 80;
  server_name localhost;

  root /home/user/BSAppBackend/public;

  try_files $uri/index.html $uri @app;

  location @app{
    proxy_pass http://app;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
  }

  error_page 500 502 504 /500.html;
  client_max_body_size 4G;
  keepalive_timeout 10;
}
```