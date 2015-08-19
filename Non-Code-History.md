
```
laravel new careapp_laravel
php artisan make:controller UsersController
composer require barryvdh/laravel-cors 0.7.x
```

nginx config

```
# /etc/nginx/sites-enabled/careapp
server {
    listen  80;
    server_name careapp.localhost;
    root /var/www/careapp_laravel/public;
    index index.php;
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```