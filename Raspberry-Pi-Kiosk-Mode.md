## Install dependencies

```bash
sudo apt-get install chromium-browser
sudo apt-get install unclutter
```

## Activate Kiosk Mode

```bash
sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
```
Add this content:

```bash
@unclutter
@xset s off
@xset -dpms
@xset s noblank
@chromium-browser --incognito --kiosk http://openmarketplace.org/kiosk 
```