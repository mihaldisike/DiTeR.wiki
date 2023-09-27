
create a variable container the ip of on the container, substitute that in the code below and create a php file that will be specified in the nginx conf container the code below.

location ~ \.php$ {
    include fastcgi_params;
    fastcgi_index  index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    #try files $uri =404;
    fastcgi_pass $ipcontainer:9001;
}
index index.php;
