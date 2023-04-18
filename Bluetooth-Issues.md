# List of Helpful BLE Issues

* [#425](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/425#issuecomment-1190864279): Docker/Noble Issue
* [#511](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/511#issuecomment-1292801346): Bluetooth HCI socket failing to download

# For Docker:

For most systems, the Dbus socket is in `/run/dbus`. The socket must be available in the container for a Homebridge plugin to be able to connect to Dbus and access the Bluetooth adapter. When starting with docker run, this can be accomplished by adding `-v /run/dbus:/run/dbus:ro` to the command. If the Dbus socket is in `/var/run/dbus` on the host system, use `-v /var/run/dbus:/run/dbus:ro` instead.

If you are using Docker Compose, add something like the following (adjust as necessary) to your volumes section:

```
volumes:
  - /run/dbus:/run/dbus:ro
```

# Steps that may help resolve BLE Issues From Issue #691

1. SSH into the server
2. `cd /var/lib/homebridge/node_modules/@switchbot`
3. use `ls -a` to see all folders
4. due to the failed update you will most likely have 2 folders there, one has a dot at the beginning which makes it invisible (that's why you need to use ls -a). Rename both folders with `mv foldername foldername-backup`
5. open the Homebridge shell with `sudo hb-shell`
6. install the bluetooth-hci-socket manually via `npm i @abandonware/bluetooth-hci-socket`. This will remove some SwitchBot Plugin files and folders, but don't worry.
7. After finishing the installation, exit the hb-shell via `exit`
8. The folder with the dot at the beginning needs to be renamed to homebridge-switchbot with `mv .foldername-backup homebridge-switchbot`
9. Reboot time -> `sudo reboot`
10. Use the Homebridge UI to update the Switchbot plugin and afterwards use ssh to restart the server again.
11. Done