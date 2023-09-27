
create a variable container the ip of on the container, substitute that in the code below and create a php file that will be specified in the nginx conf container the code below.

```ini
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_index  index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    #try files $uri =404;
    fastcgi_pass $ipcontainer:9001;
}
index index.php;
```

then create the php settings for every environment. 
```ini
cat << EOF > percorsoconatiner/etc/php8/fpm/php-fpm.d/www.conf 
[9000]

user = wwwrun
group = www

listen = $ipcontainer:9000

pm = dynamic

pm.max_children = 5

pm.start_servers = 2

pm.min_spare_servers = 1

pm.max_spare_servers = 3
EOF
```