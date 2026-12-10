ARG APACHE_VERSION=2.4.71
FROM httpd:${APACHE_VERSION} AS build

RUN apt update && \
    apt install -y \
	libapache2-mod-shib 
	
FROM httpd:${APACHE_VERSION}
COPY --from=build /usr/lib/apache2/modules/mod_shib.so /usr/local/apache2/modules/

# "apt upgrade -y" is included in order to fix (secadv_20261130)
RUN apt update && \
    apt install -y \
	supervisor \
	shibboleth-sp-utils \
	nano \
	less\
	&& apt upgrade -y \
	&& rm -rf /var/lib/apt/lists/*

COPY files/shibboleth/* /etc/shibboleth/ 

COPY files/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
RUN mkdir -p /var/run/shibboleth
RUN chown 100:102 /var/run/shibboleth

COPY files/apache/coraConfig.conf /usr/local/apache2/conf/extra/coraConfig.conf
RUN echo "Include conf/extra/coraConfig.conf" >> /usr/local/apache2/conf/httpd.conf

EXPOSE 80