# Setting up the kiln Pi from scratch

Steps to rebuild the kiln controller on a fresh Raspberry Pi OS card
(Raspberry Pi Zero W, hostname `kiln`, user `bjorn`).

## 1. Image the card

Use Raspberry Pi Imager and set the hostname (`kiln`), user (`bjorn`),
Wi-Fi network and country (`CA`), time zone and SSH access in its settings.

Boot the Pi and log in from your PC:

```
ssh bjorn@kiln.local
```

Plain `kiln` (without `.local`) only works once Tailscale is set up (step 5).

## 2. SSH keys

From the folder on your PC that holds a backup of the home folder, copy the
`.ssh` folder over. It contains the GitHub key (`id_github`) and its
`config` entry (`github-kiln`):

```
scp -r .ssh bjorn@kiln.local:~/
```

If you don't have a backup, `docs/authorized_keys` in this repo has the
public keys for logging in (PC and phone):

```
mkdir -p ~/.ssh
cp ~/kiln-controller/docs/authorized_keys ~/.ssh/authorized_keys
```

Then, on the Pi:

```
chmod 700 ~/.ssh && chmod 600 ~/.ssh/*
ssh -T git@github-kiln      # should greet you by your GitHub username
```

Without a backup you need a new GitHub key: run
`ssh-keygen -f ~/.ssh/id_github`, add `~/.ssh/id_github.pub` on GitHub
(your account's SSH keys, or the repo's deploy keys with write access), and
recreate `~/.ssh/config`:

```
Host github-kiln
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github
    IdentitiesOnly yes
```

Keep a separate SSH session open while testing logins from your PC and
phone in a new window, so you can't lock yourself out.

## 3. Packages and git

```
sudo apt update
sudo apt install git python3-pip python3-dev
sudo apt install tmux        # optional, for running things that outlive your SSH session
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 4. Kiln controller

```
cd ~
git clone -b pi git@github-kiln:bjornicus/kiln-controller.git
cd kiln-controller
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

Copy back anything from a backup that isn't in git:

- `db/firings.db`, plus `db/firings.db-wal` and `db/firings.db-shm` if they
  exist (always copy all three together)
- `storage/schedules.json`
- any profiles in `storage/profiles/` that weren't committed
- `tuning.csv`

**Do not copy `state.json` or `state.json.tmp`.** They hold an in-progress
firing, and the controller would resume it on boot.

Run `sync` after copying files.

Test the hardware with the kiln's breaker **off**. The test scripts need the
virtual environment active:

```
source venv/bin/activate
./test-thermocouple.py
./test-output.py
deactivate
```

Install and start the service:

```
./start-on-boot
sudo systemctl start kiln-controller
systemctl status kiln-controller
```

Optional: add `Restart=on-failure` under `[Service]` in
`/etc/systemd/system/kiln-controller.service`, then
`sudo systemctl daemon-reload`, so the controller restarts if it crashes.

## 5. Tailscale

If an old `kiln` machine is in the Tailscale admin console, delete it first,
so the new one gets the name `kiln` instead of `kiln-1`.

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo tailscale set --auto-update
```

`tailscale up` prints a link; open it to add the Pi to your tailnet.

## 6. Keep a record of reboots and power trouble

Make the system log survive reboots:

```
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=100M\n' | sudo tee /etc/systemd/journald.conf.d/99-persistent.conf
sudo systemctl restart systemd-journald
sudo journalctl --flush
ls /var/log/journal          # should show one folder with a long hex name
```

Useful commands afterwards:

| Command | What it tells you |
|---|---|
| `uptime -s` | When the current boot started |
| `journalctl --list-boots` | Every logged boot, with start and end times |
| `journalctl -b -1 -n 40` | The last lines before the previous reboot |
| `vcgencmd get_throttled` | Power trouble since this boot; `0x0` is good |
| `journalctl -k -g voltage` | Under-voltage warnings (add `-b -1` for the previous boot) |

If the previous boot ends with shutdown messages, something asked it to
reboot. If the log just stops, it lost power or froze.

## 7. Back up the Wi-Fi settings

Power cuts have twice left the Wi-Fi settings files in `/etc/netplan/`
empty, after which the Pi boots but never joins Wi-Fi. Keep a copy:

```
sudo cp -a /etc/netplan /home/bjorn/netplan-backup
```

To restore, from a monitor and keyboard or another way onto the Pi:

```
sudo cp -a /home/bjorn/netplan-backup/. /etc/netplan/
sudo netplan apply
```

## Power notes

- The Pi is powered from a USB battery pack, to keep its ground separate
  from the mains. Wall chargers (including 2-prong ones) caused intermittent
  thermocouple short-to-ground errors at high temperature.
- If the battery stops charging or runs flat, the Pi brownouts and reboots
  repeatedly, which is what corrupted the Wi-Fi settings before. Some
  battery packs also briefly cut their output when the charger is connected
  or disconnected.
- Use `sudo shutdown now` before unplugging the Pi whenever you can.
- Check `vcgencmd get_throttled` after a firing.
