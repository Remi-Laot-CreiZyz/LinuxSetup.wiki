## Mounting the volume on linux

```
sudo mkdir /media/work
sudo chown {USER} /media/work
sudo echo '# windows / linux shared data volume' >> /etc/fstab
sudo echo '{VOLUME} /media/work ntfs umask=0022,gid=27,uid=1000 0 0' >> /etc/fstab
```

## Checking volume NAME or UUID
* Printing volume NAME(s)
```
lsblk
```
* Printing volume UUID
```
ls -l /dev/disk/by-uuid
```