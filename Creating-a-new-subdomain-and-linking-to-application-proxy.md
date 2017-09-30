* Open route53, create a new A record
* Open nginx config file `/etc/nginx/sites-available/default`
* Link to a repo 
```    
     server {
        listen XX;
        server_name --URL HERE--;

       root --REPO LOCATION ON SERVER HERE--;
       index index.html index.htm index.php;

        location / {
               try_files $uri $uri/ /index.php$is_args$args;
        }
        location ~ \.php$ {
               fastcgi_split_path_info ^(.+\.php)(/.+)$;               
               fastcgi_pass unix:/var/run/php5-fpm.sock;
               fastcgi_index index.php;
               include fastcgi_params;
        }
    }
```
* Link to a proxy
```
    server {
        listen XX;
        server_name --URL HERE--;

        location / {
            proxy_pass --PROXY URL HERE (E.G. http://localhost:3663)--;
        }   
    }
```
* Restart nginx service `sudo service nginx restart`