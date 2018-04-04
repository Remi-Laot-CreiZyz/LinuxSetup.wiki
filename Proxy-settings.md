# Setup proxy

## Environment

> sudo touch /etc/environment
> sudo echo 'http_proxy="http://proxy.rd.francetelecom.fr:8080"' >> /etc/environment
> sudo echo 'https_proxy="http://proxy.rd.francetelecom.fr:8080"' >> /etc/environment
> sudo echo 'ftp_proxy="http://proxy.rd.francetelecom.fr:8080"' >> /etc/environment

## Git

> git config --global http.proxy http://proxy.rd.francetelecom.fr:8080
> git config --global https.proxy http://proxy.rd.francetelecom.fr:8080

# Unset proxy

## Environment

> sudo sed -i -e '/http_proxy=/d' /etc/environment
> sudo sed -i -e '/https_proxy=/d' /etc/environment
> sudo sed -i -e '/ftp_proxy=/d' /etc/environment

## Git

> git config --global --unset http.proxy
> git config --global --unset https.proxy