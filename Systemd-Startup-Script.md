Create file */usr/lib/systemd/system/btpd.service*

Place text in file:
```ini
[Unit]
Description=Bit Torrant Protocol Daemon
After=syslog.target
After=network.target

[Service]
Type=forking
User=USERNAMEHERE
Group=USERNAMEHERE
PIDFile=/home/USERNAMEHERE/.btpd/pid
ExecStart=/bin/btpd
ExecStop=/bin/btcli kill
TimeoutSec=300

[Install]
WantedBy=multi-user.target
```
Replace **USERNAMEHERE** with the user you would like to run btpd as.

Enable service: `systemctl enable btpd.service`  
Alternativly you can run `systemctl start btpd.service` and `systemctl stop btpd.service` to start and stop btpd.