FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y apache2 && \
    rm -rf /var/lib/apt/lists/*

RUN a2enmod proxy proxy_http

COPY flask-app.conf /etc/apache2/sites-available/flask-app.conf
RUN a2ensite flask-app && a2dissite 000-default

COPY index.html /var/www/html/index.html

EXPOSE 80

CMD ["apache2ctl", "-D", "FOREGROUND"]
