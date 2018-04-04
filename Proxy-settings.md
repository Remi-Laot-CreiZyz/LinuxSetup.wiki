# Setup proxy

## Environment

```
sudo touch /etc/environment
sudo echo 'http_proxy="{HTTP_PROXY}"' >> /etc/environment
sudo echo 'https_proxy="{HTTPS_PROXY}"' >> /etc/environment
sudo echo 'ftp_proxy="{FTP_PROXY}"' >> /etc/environment
```

## Git

```
git config --global http.proxy {HTTP_PROXY}
git config --global https.proxy {HTTPS_PROXY}
```

# Unset proxy

## Environment

```
sudo sed -i -e '/http_proxy=/d' /etc/environment
sudo sed -i -e '/https_proxy=/d' /etc/environment
sudo sed -i -e '/ftp_proxy=/d' /etc/environment
```

## Git

```
git config --global --unset http.proxy
git config --global --unset https.proxy
```