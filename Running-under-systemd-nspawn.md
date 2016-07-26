_WIP_

```
#Setup ubuntu tree:
debootstrap --arch=amd64 precise ./ubuntu

#Clone sync engine
git clone https://github.com/nylas/sync-engine.git ubuntu/sync-engine

#Spawn OS:
systemd-nspawn -D ./ubuntu/

#Setup resolv.conf:
rm /etc/resolv.conf
echo nameserver 8.8.8.8 > /etc/resolv.conf

#Run setup.sh
cd /sync-engine
./setup.sh
```
