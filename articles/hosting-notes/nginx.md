<!--
{
    "source": "https://docs.joomla.org/Nginx",
    "title": "Nginx",
    "description": " ",
    "author": ""
}
-->

<a href="http://nginx.org/"
rel="nofollow noreferrer noopener">Nginx</a> je lehký webový server,
který obsluhuje
<a href="https://en.wikipedia.org/wiki/Nginx"
rel="nofollow noreferrer noopener">přibližně 33 %</a> webových
serverů napříč všemi doménami. Pokud nemáte specifické požadavky,
které vyžadují robustní webový server, jako je Apache, mnohem lepší
volbou je použít Nginx.

Níže jsou uvedeny pokyny, jak zprovoznit Joomla! pomocí <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">příkladu PHP FastCGI</a>.

## Instalace Nginx

V Ubuntu spusťte *aptitude install Nginx*. V ostatních distribucích
spusťte odpovídající správce balíčků nebo se podívejte na <a
href="https://www.nginx.com/resources/wiki/start/topics/tutorials/install/"
rel="nofollow noreferrer noopener">stránku instalace Nginx</a>.

## Instalace PHP FastCGI

V Ubuntu si přečtěte <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">příklad PHP FastCGI</a>.

V Gentoo bude PHP spuštěno jako služba FastCGI (FPM), takže server Nginx
bude PHP spouštět jako samostatný proces:

    # echo "dev-lang/php gd gd2 curl simplexml tokenizer dom tidy sqlite xml fpm cgi" >> /etc/portage/package.use
    # emerge php

Výchozí nastavení PHP-FPM jsou vhodná pro většinu serverů. Pro speciální
konfigurace navštivte
<a href="http://php.net/manual/en/install.fpm.php"
rel="nofollow noreferrer noopener">stránku PHP FPM</a>.

## Konfigurace Nginx

Konfigurační soubory Nginx se nacházejí v:

- `/etc/nginx/sites-available/` v Ubuntu (pro weby spuštěné na dané
  instanci Nginx)
- `/etc/nginx/nginx.conf` v Gentoo a Raspbianu (Debianu optimalizovaném
  pro Raspberry Pi)

Zde je ukázkový konfigurační soubor Nginx, *joomla.conf*, který můžete
znovu použít pro všechny weby s povoleným Nginx.

    server {
      listen 80;
        server_name YOUR_DOMAIN;
        server_name_in_redirect off;

        access_log /var/log/nginx/localhost.access_log;
        error_log /var/log/nginx/localhost.error_log info;

        root PATH_ON_SERVER;
        index index.php index.html index.htm default.html default.htm;
        # Support Clean (aka Search Engine Friendly) URLs
        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        # add global x-content-type-options header
        add_header X-Content-Type-Options nosniff;

        # deny running scripts inside writable directories
        location ~* /(images|cache|media|logs|tmp)/.*\.(php|pl|py|jsp|asp|sh|cgi)$ {
            return 403;
            error_page 403 /403_error.html;
        }

        location ~ \.php$ {
          fastcgi_pass  127.0.0.1:9000;
          fastcgi_index index.php;
          include fastcgi_params;
          fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          include /etc/nginx/fastcgi.conf;
        }

        # caching of files
        location ~* \.(ico|pdf|flv)$ {
            expires 1y;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|swf|xml|txt)$ {
            expires 14d;
        }

    }

Věnujte pozornost několika věcem:

1.  Parametr *fastcgi_pass* je nastaven na *127.0.0.1:9000*,
    což odpovídá portu, na kterém je nakonfigurováno naslouchání FPM. To
    znamená, že procesy PHP můžete spouštět na samostatných serverech.
    V Gentoo najdete tuto konfiguraci v souboru
    */etc/php/fpm-php5.3/php-fpm.conf/*.
2.  Nezapomeňte výše nahradit YOUR_DOMAIN a PATH_ON_SERVER podle své
    domény a cesty k Joomla na serveru.

## Podpora GZip

Pokud potřebujete podporu komprese GZip, přidejte do části
*http* hlavního konfiguračního souboru Nginx následující sekci:

    gzip on;
    gzip_http_version 1.1;
    gzip_comp_level 6;
    gzip_min_length 1100;
    gzip_buffers 4 8k;
    gzip_types text/plain application/xhtml+xml text/css application/xml application/xml+rss text/javascript application/javascript application/x-javascript
    gzip_proxied any;
    gzip_disable "MSIE [1-6]\.";

## Zdroje

- <a href="https://wiki.gentoo.org/wiki/Nginx"
rel="nofollow noreferrer noopener">Nginx v Gentoo</a>
- <a href="https://kevinworthington.com/nginx-for-windows/"
  rel="nofollow noreferrer noopener">Nginx pro Windows</a>
- <a
  href="https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview"
  rel="nofollow noreferrer noopener">Nginx v Ubuntu</a>
- <a
  href="https://www.debianadmin.com/howto-install-nginx-webserver-in-debian.html"
  rel="nofollow noreferrer noopener">Nginx v Debianu</a>
- <a href="https://www.php.net/manual/en/install.fpm.php"
  rel="nofollow noreferrer noopener">Instalace a konfigurace PHP-FPM</a>
- <a
  href="https://docs.nginx.com/nginx/admin-guide/web-server/compression/"
  rel="nofollow noreferrer noopener">Komprese a dekomprese</a>
- <a href="https://www.nginx.com/blog/creating-nginx-rewrite-rules/"
  rel="nofollow noreferrer noopener">Vytváření pravidel pro přepisování v NGINX</a>
- <a href="http://nginx.org/en/docs/http/request_processing.html"
  rel="nofollow noreferrer noopener">Jak Nginx zpracovává požadavek</a>

*Přeloženo webem openai.com*