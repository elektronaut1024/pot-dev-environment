FROM php:8.4-fpm

RUN apt update

RUN docker-php-ext-install opcache
RUN docker-php-ext-install mysqli

RUN apt update && apt install -y \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libpng-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd
    
RUN apt update && apt install -y \
        libxml2-dev \
    && docker-php-ext-install dom

RUN apt update && apt install -y \
        libzip-dev \
    && docker-php-ext-install zip

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

USER root
RUN mkdir -p /pot/bulk && chown -R 1000:1000 /pot/bulk
RUN mkdir -p /pot/data && chown -R 1000:1000 /pot/data
RUN mkdir -p /pot/app/wordpress/wp-content/uploads && chown -R 1000:1000 /pot/app/wordpress/wp-content/uploads
USER 1000

RUN mkdir -p /pot/bulk/logs
RUN mkdir -p /pot/bulk/temp
 
# Set workdir
WORKDIR /pot/app