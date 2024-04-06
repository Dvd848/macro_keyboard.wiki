There are many ways to configure the script to run on startup. Using `systemd` was tested and worked well.

Let's assume that the script was saved to `/home/pi/macro_keyboard/macro_keypad.py`, the keyboard device is `/dev/input/by-id/usb-04d9_1203-event-kbd` and the configuration file is `/home/pi/macro_keyboard/config.json`.

First, create a new file under `/lib/systemd/system/`:

```console
$ nano /lib/systemd/system/macro_keyboard.service
```

Edit the following contents, and save:

```
[Unit]
Description=Macro Keyboard
After=multi-user.target

[Service]
Type=idle
ExecStart=/usr/bin/python3 /home/pi/macro_keyboard/macro_keypad.py run -d /dev/input/by-id/usb-04d9_1203-event-kbd -m /home/pi/macro_keyboard/config.json

[Install]
WantedBy=multi-user.target
```

You can start the service with `sudo systemctl start macro_keyboard.service`, enable it to start on boot with `sudo systemctl enable macro_keyboard.service`, restart it with `sudo systemctl restart macro_keyboard.service` and check the status with `sudo systemctl status macro_keyboard.service`.