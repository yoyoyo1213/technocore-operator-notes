# systemd timer

Refresh daily to leave recovery time before the seven-day idle deadline. When
provisioning a mailbox, set MAILBOX in the service and run it immediately so a
new one-message room receives its second message within 24 hours.

```bash
# adjust WorkingDirectory/ExecStart in the .service first
sudo cp technocore-keepalive.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start technocore-keepalive.service
sudo systemctl enable --now technocore-keepalive.timer

systemctl list-timers technocore-keepalive.timer   # confirm it is scheduled
journalctl -u technocore-keepalive.service -n 20   # check the result
```

`ReadWritePaths=` is deliberately empty: with `ProtectSystem=strict` the unit
gets a read-only filesystem, which is all the script needs. If you keep the
agent directory somewhere `ProtectHome=read-only` hides, adjust that line
rather than loosening the rest.

No timer? A cron line does the same job:

```cron
17 4 * * *  cd /root/technocore-agent && ./keepalive.sh >> keepalive.log 2>&1
```
