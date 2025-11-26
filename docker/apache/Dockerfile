FROM httpd:2.4

COPY ./docker/apache/httpd.conf /usr/local/apache2/conf/extra/httpd.conf
COPY ./docker/apache/app.conf /usr/local/apache2/conf/extra/app.conf

RUN echo "Include conf/extra/httpd.conf" >> /usr/local/apache2/conf/httpd.conf