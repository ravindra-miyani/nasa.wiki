# Complete guideline for NASA API
**Setup development environment**
          
   1. Install PhalconPHP Framework.
   2. Setup Nginx or alternative web server. I have used nginx as web server. following is the complete nginx configuration.
>    server {
>         listen   80;
>      

>         server_name www.nasa.in;
>         root /usr/share/nginx/html/projects/nasa;
>         index index.php index.html index.htm;

>         autoindex on;
>       
>         location  /api {
>             alias /usr/share/nginx/html/projects/nasa/api/public/;
>             index index.php; 
>             rewrite ^/api/(.*)$  /api/index.php?_url=/ last;

>             location ~ \.php$ {
>                 fastcgi_split_path_info ^(.+?\.php)(/.*)?$;
>                 fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
>                 fastcgi_index index.php;
>                 include fastcgi_params;
>                 fastcgi_param SCRIPT_FILENAME $request_filename;
>             }      
>         }



>         # pass the PHP scripts to FastCGI server listening on the php-fpm socket
>         location ~ \.php$ {
>                 try_files $uri =404;
>                 fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
>                 fastcgi_index index.php;
>                 fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
>                 include fastcgi_params;
>                 
>         }

>         location ~ /\.ht {
>                 deny all;
>         }


> }


**Complete NASA API List.**

   1. http://www.nasa.in/api/neo/save-neo (Get NEO from NASA and stores it in our database)
       - Output :  {"content":{"message":"Data saved successfully"}}  
 
   2. http://www.nasa.in/api/neo/hazardous (Get potentially hazardous asteroids)
       - Output :  {"content":{"message":"Data saved successfully"}}  
 
            


           

                 