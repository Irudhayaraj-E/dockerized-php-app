FROM php:7.4-apache

# Install PDO MySQL driver
RUN docker-php-ext-install pdo pdo_mysql
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html
# Copy app source
COPY . /var/www/html/
