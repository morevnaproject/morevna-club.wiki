## Mount additional volumes

```
/dev/nbd1 /home  rw,noatime 0 2
/dev/nbd2 /home/render   rw,noatime 0 2
```

```
blkid /dev/nbd1
nano /etc/systemd/system/home.mount
```

```
[Unit]
Description=Mount NDB Volume at boot

[Mount]
What=UUID="89eb668b-fe38-4131-b681-f72882130850"
Where=/home
Type=ext4
Options=defaults,rw,noatime

[Install]
WantedBy=multi-user.target
```

```
blkid /dev/nbd2
nano /etc/systemd/system/home-render.mount
```

```
[Unit]
Description=Mount NDB Volume at boot

[Mount]
What=UUID="58a50a1e-c609-42a9-add6-80a0c55093a3"
Where=/home/render
Type=ext4
Options=defaults,rw,noatime

[Install]
WantedBy=multi-user.target
Requires=home.mount
After=home.mount
```

```
mkdir /var/discourse
nano /etc/systemd/system/var-discourse.mount
```

```
[Unit]
Description=Mount Discourse dir

[Mount]
What=/home/discourse
Where=/var/discourse
Type=none
Options=bind


[Install]
WantedBy=multi-user.target
Requires=home.mount
After=home.mount
```

```
systemctl daemon-reload
systemctl start home.mount
systemctl enable home.mount
systemctl start home-render.mount
systemctl enable home-render.mount
systemctl start var-discourse.mount
systemctl enable var-discourse.mount
```

https://www.scaleway.com/docs/attach-and-detach-a-volume-to-an-existing-server/

## Install  software

```apt-get install mc unison```

## Launch services

/var/discourse