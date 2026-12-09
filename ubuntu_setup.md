# macbookpro setup
this guy has the best [guide](https://www.chris-wells.net/articles/2022/02/15/ubuntu-macbook-pro-mid-2019/)

## bootstick
link: latest release of mbp-ubuntu

## wifi
link: setting up
get firmware.sh file and run
option 3 get firmware from recovery image

## swap command option and ctrl fn
```bash
sudo vim /etc/modprobe.d/hid_apple.conf
options hid_apple swap_opt_cmd=1 swap_fn_leftctrl=1
options hid_appletb_kbd mode=1 autodim=1 dim_timeout=60 idle_timeout=60 double_press_switch_time=200
```

## stop auto brightness
```bash
gsettings set org.gnome.settings-daemon.plugins.power ambient-enabled false
```




# Ubuntu Desktop
[installchromehere](https://www.google.com/chrome/?platform=linux)
```bash
sudo dpkg -i google-chrome-stable_current_amd64
```

##### set power options

##### set background

##### stop sleeping on lid close
```bash
sudo vim /etc/systemd/logind.conf
```
add line 'HandleLidSwitch=ignore'

### openssh-server
[description here](https://www.strongdm.com/blog/enable-ssh-ubuntu)
```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo ufw allow ssh
sudo ufw enable
```
limit authentication attempts: edit /etc/ssh/sshd_config
uncomment MaxAuthTries 6
PasswordAuthentication no

## new-qwertz
```bash
gsettings set org.gnome.desktop.input-sources show-all-sources true
```

##### Swap CAPS and ESC
[swap caps and esc](https://medium.com/@ahmaddynugroho/swap-caps-lock-and-escape-in-ubuntu-19-10-and-use-esc-easily-in-vim-vs-code-1d3d68f18764)
```bash
sudo apt install gnome-tweaks
gnome-tweaks
```
keyboard>>Additional Layout Options>>
Caps Lock behavior>>Swap Esc and Caps Lock

##### Open pdf viewer from terminal
```bash
evince file.pdf
```

