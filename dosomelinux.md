# dosomelinux
Miscellaneous Linux Comands that can sometimes be handy

## RUST
rust toolchain with [rustup](https://rust-lang.org/tools/install/)
install with
`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

## HASKELL via GHCup
[install here](https://www.haskell.org/ghcup/)
`curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh`
now you can `cargo install ...`

## BREW
[brew.sh](brew.sh)
install
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"'

## ubuntu release
```bash
lsb_release -a
echo $XDG_SESSION_TYPE  # check for wayland or xwayland
```

## Basics
`cat <FILE>` prints out a file in terminal

```bash
lscpu		# show cpu stats
htop		# apt install htop, cpu performance/load
```

## sysbench
run a system benchmark with 
[sysbench](https://askubuntu.com/questions/634513/cpu-benchmarking-utility-for-linux)
```bash
sudo apt install sysbench		# install
sysbench cpu run			# single thread benchmark
sysbench --threads="$(nproc)" cpu run	# all cores benchmark
```
[cpu comparison](https://www.cpubenchmark.net/compare/5138vs3425vs3042/AMD-Ryzen-7-7735HS-vs-Intel-i7-9750H-vs-Intel-i5-8250U)
22130 cel laptop  = AMD-Ryzen-7-7735HS
10540 macbook pro = Intel-i7-9750H
5777  hp probook  = Intel-i5-8250U

##### File Permissions
short explanation of setting file permissions (here)[https://gps.uml.edu/tutorials/unix-linux/unix/chmod.htm#:~:text=The%20%22chmod%22%20command%20modifies%20the,search%20permissions%20of%20specified%20directories.&text=%5Bwho%5D%20refers%20to%20who%20you,%3A%20read%2C%20write%20or%20execute.]
```bash
sudo chmod 777 <FILE/DIRECTORY>
```
user=rwx, group=rwx, other=rwx
To see current permissions use.
```bash
ls -l
```
use -a to list hidden files

##### cron jobs with crontab
config crontab file with:
```bash
crontab -e

* * * * * "command to be executed"
- - - - -
| | | | |
| | | | ----- Day of week (0 - 7) (Sunday=0 or 7)
| | | ------- Month (1 - 12)
| | --------- Day of month (1 - 31)
| ----------- Hour (0 - 23)
------------- Minute (0 - 59)

*/30 * * * * # repeat job every 30 mins
@reboot # run command at boot/reboot
```
```bash
sleep 15 && sudo click --dpdk -- /home/ubuntu/click/Demonstrator.click

*/30 * * * * /usr/bin/rclone bisync gdrive:sync ~/google-drive --backup-dir1 gdrive:trash --backup-dir2 ~/google-trash --log-file ~/.rclone-bisync.log --log-level INFO
```

##### keep ubuntu from sleeping
```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```
use unmask instead of mask to turn feature back on


##### find the differences in two files with
```bash
grep -Fxvf file1 file2
```
results in everything in file 2 that is not in file 1

(source here)[https://github.com/jgarff/rpi_ws281x]

##### find text in files across multiple files
and display the files they're in

```bash
grep -rnw 'where/to/look' -e 'what_to_look_for'
```
shift hashtag on german keyboard ' apostrophe is optional

[from here](https://stackoverflow.com/questions/16956810/find-all-files-containing-a-specific-text-string-on-linux)

##### Rclone
instructions [here](https://ucr-research-computing.github.io/Knowledge_Base/how_to_mount_google_drive.html)
`curl https://rclone.org/install.sh | sudo bash`

