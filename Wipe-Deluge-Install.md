# stop services

```bash
systemctl stop deluged
systemctl disable deluged
systemctl stop deluge-web
systemctl disable deluge-web
```

# remove deluge-* service files

```bash
rm -rf /etc/systemd/system/deluge*.service
```

# reload daemon

```bash
systemctl daemon-reload
systemctl reset-failed
```

# remove deluge components

```bash
yum remove deluge-* -y
```