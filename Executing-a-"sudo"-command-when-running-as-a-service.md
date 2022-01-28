If you've used `systemd` to configure the script to run as a service (as explained [here](https://github.com/Dvd848/macro_keyboard/wiki/Configuring-the-script-to-run-on-startup)), you might have trouble executing `sudo` commands. In such a case, running `sudo systemctl status macro_keyboard.service` will display the following error:

```
We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:
    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.
sudo: no tty present and no askpass program specified
```

Running the command without `sudo` might display an error containing `Interactive authentication required` instead.

In order to run a command via `sudo`, it's possible to add it to `sudoers` (careful - you want to be very picky with the commands you add).

Let's assume that the service is running as `nobody`. This can be verified by executing `whoami` via the script and checking the result via `sudo systemctl status macro_keyboard.service`:

```console
$ sudo systemctl status macro_keyboard.service
● macro_keyboard.service - Macro Keyboard

   Loaded: loaded (/lib/systemd/system/macro_keyboard.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2022-01-28 18:17:49 IST; 22min ago
 Main PID: 19209 (python3)
    Tasks: 1 (limit: 2059)
   CGroup: /system.slice/macro_keyboard.service
           └─19209 /usr/bin/python3 /home/pi/macro_keyboard/macro_keypad.py run -d /dev/input/by-id/usb-04d9_1203-event-kbd -m /home/pi/macro_keyboard/config.json

Jan 28 18:17:49 mypi systemd[1]: Started Macro Keyboard.
Jan 28 18:35:16 mypi python3[19209]: nobody
```

Let's also assume that the `sudo` command we want to add is `/bin/systemctl restart macro_keyboard_bt.service` (I needed this after connecting an additional Bluetooth numpad to the RPi).

Add a new group called `appadmin` and add `nobody` to it:

```console
$ sudo addgroup appadmin
Adding group `appadmin' (GID 1001) ...
Done.
$ sudo usermod -a -G appadmin nobody
```

Then execute `sudo visudo` and add the following to the end of the file:

```
%appadmin ALL= NOPASSWD: /bin/systemctl restart macro_keyboard_bt.service
```

Now, we should be allowed to execute that specific `sudo` command from within our script:

```json
        {
           "Name": "Restart Bluetooth Keyboard Service",
           "KeyCode": "KEY_KPMINUS",
           "Action": ["sudo", "/bin/systemctl", "restart", "macro_keyboard_bt.service"]
        }
```