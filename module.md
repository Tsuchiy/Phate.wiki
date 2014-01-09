# 非同期Http通信サーバサイド PHPフレームワーク "Phate"

---

## システム環境  

想定実行環境を参考用に記載しておきます。  

### OS


    CentOS(6.4)

### ライブラリ


    "Japanese Support"   
    "development tools"   
    Apache(2.2)  
    php(5.5)  
    mysql(5.6)  
    memcached  
    libyaml  
    libyaml-devel  
    libmemcached(1.0.16)  
    libmemcached-devel(1.0.16)  
    libcurl  
    libcurl-devel  
    msgpack  
    redis  

### PHP


    php
    php-devel
    php-common
    php-cli
    php-pdo
    php-mysql
    php-mbstring
    php-mcrypt
    php-xml
    php-pear

### pecl


    yaml
    igbinary
    memcached --enable-memcached-igbinary
    zendopcache-beta(PHP5.4以下の場合APCで代用)
    msgpack-beta
    xdebug(profile用)

### pear


    PHPUnit,PHPUnit2(UnitTest用)

### etc


    PHPredis(https://github.com/nicolasff/phpredis)

/phate/lib/vendor以下に


    ・HTML-Emoji(フィーチャフォン向け)(http://libemoji.com/)  
    ・OAuth(gadgetサーバ経由のOAuth通信 https://code.google.com/p/oauth-php/ )  
    ・Twig(レンダラ用)  
    ・Fluent(fluent-logger-php, https://github.com/fluent/fluent-logger-php/tree/master/src)  
    ・AWS SDK(includeすると超重いので要注意)（※次期拡張予定）  

### Database

MySQLを使用します


    http://cdn.mysql.com/Downloads/MySQL-5.6/MySQL-shared-compat-5.6.xx-1.el6.x86_64.rpm
    http://cdn.mysql.com/Downloads/MySQL-5.6/MySQL-shared-5.6.xx-1.el6.x86_64.rpm 
    http://cdn.mysql.com/Downloads/MySQL-5.6/MySQL-server-5.6.xx-1.el6.x86_64.rpm 
    http://cdn.mysql.com/Downloads/MySQL-5.6/MySQL-devel-5.6.xx-1.el6.x86_64.rpm 
    http://cdn.mysql.com/Downloads/MySQL-5.6/MySQL-client-5.6.xx-1.el6.x86_64.rpm


### apache

rewriteModuleを使用できるようにしてください。  
（Allow overrideなど含む）
以下vhost.confの例


    NameVirtualHost *:80
    
    <VirtualHost *:80>
    
        ServerName (ServerName)
    
        DocumentRoot (DocumentRoot)
        <Directory (DocumentRoot)>
            Options FollowSymLinks
            AllowOverride All
    
            Order allow,deny
            Allow from all
            SetEnv (プロジェクト名)_ENV (プロジェクト環境変数)
        </Directory>
    
        LogFormat "%{X-Forwarded-For}i %l %u %t \"%r\" %>s %b %D \"%{Referer}i\" \"%{User-Agent}i\"" local-combined
        LogLevel warn
        ErrorLog logs/app_local_error_log
        CustomLog logs/app_local_access_log local-combined
    </VirtualHost>


### nginx

nginx + php-fpm(FastCgi,下記例ですとwww.sockでsocket通信できるようにしておいてください)時の  
virtual.conf例  


    server {
        listen       80;
        server_name  default;
    
        charset utf-8;
        # access_log  /var/log/nginx/host-kingdom-dev.access.log  main;
    
        # space problem
        if ($request_uri ~ " ") {
          return 444;
        }
    
        location ~ ^/(.*)/(.*)/(.*)$ {
            root           (DocumentRoot);
            fastcgi_pass   unix:/tmp/php-fpm.sock;
            fastcgi_param  SCRIPT_FILENAME  $document_root/index.php;
            include        fastcgi_params;
            fastcgi_param  QUERY_STRING     module=$1&controller=$2&$query_string;
        }
    
        location ~ ^/$ {
            root           (DocumentRoot);
            fastcgi_pass   unix:/tmp/php-fpm.sock;
            fastcgi_param  SCRIPT_FILENAME  $document_root/index.php;
            include        fastcgi_params;
            fastcgi_param  QUERY_STRING     module=index&controller=Index&$query_string;
        }
    
        location ~ \.php$ {
            root           (DocumentRoot);
            fastcgi_pass   unix:/tmp/php-fpm.sock;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }
    
        location ~ /\.ht {
            deny  all;
        }
    
        location / {
            root   /(DocumentRoot);
            if (!-e $request_filename){
            }
        }
    
        location = /robots.txt  { access_log off; log_not_found off; }
        location = /favicon.ico { access_log off; log_not_found off; }
    
        #error_page  404              /404.html;
    
        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/share/nginx/html;
        }
    
        # healthcheck
        location = /system/health {
          include /usr/local/etc/nginx/conf/fastcgi_params;
          fastcgi_param SCRIPT_FILENAME /system/health;
          fastcgi_pass unix:/tmp/php-fpm.sock;
        }
    
        # php-fpm status
        location = /system/php_fpm_status {
          include /usr/local/etc/nginx/conf/fastcgi_params;
          fastcgi_param SCRIPT_FILENAME /system/php_fpm_status;
          fastcgi_pass unix:/tmp/php-fpm.sock;
          access_log off;
          allow 127.0.0.1;
          deny all;
        }
    
        # nginx status
        location = /system/nginx_status {
          stub_status on;
          access_log off;
          allow 127.0.0.1;
          deny all;
        }
    
    }


