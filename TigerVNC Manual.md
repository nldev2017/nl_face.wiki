# TigerVNC Manual

## History

| Editor      | Modified At | Comments                            |
| ----------- | ----------- | ----------------------------------- |
| baikangwang | 7/28/2017   | Initial                             |

## Launch Remote Desktop Access

login each linux user through ssh, and run the bash script ./start_vnc.sh

```bash
ssh baikang@192.168.99.33
./start_vnc.sh
exit

ssh penny@192.168.99.33
./start_vnc.sh
exit

ssh tianjin@192.168.99.33
./start_vnc.sh
exit
```

## VNC Viewer

### Install

For windows

* Tiger VNC Viewer: <https://bintray.com/tigervnc/stable/download_file?file_path=vncviewer-1.8.0.exe>

### Connect to VNC Server

Take the user baikang for example, it is assigned port 5

Launch the VNC Viewer

![viewer client](viewer.png)

Enter host ip and post

![host and port](viewer_host_port.png)

Enter password

![password and port](viewer_auth.png)

Remote access desktop

![desktop](viewer_desktop.png)

## Install TigerVNC

### Fedora 25

```bash
dnf install tigervnc-server
```

## Configure TigerVNC

### If Firewall is running, all VNC service

```bash
sudo firewall-cmd --add-service=vnc-server --permanent
sudo firewall-cmd --reload
```

### Configure TigerVNC launcher for a user

take user `baikang` for example

```bash
# ssh
ssh baikang@192.168.99.33
# set VNC password
vncpasswd
Password:
Verify:
Would you like to enter a view-only password (y/n)? n

# start VNC server
vncserver :5 -geometry 1024x768 -depth 24
xauth:  file /home/fedora/.Xauthority does not exist

New 'nltc278.corp.tcc.inet:1 (baikang)' desktop is nltc278.corp.tcc.inet:5

Creating default startup script /home/baikang/.vnc/xstartup
Starting applications specified in /home/baikang/.vnc/xstartup
Log file is /home/fedora/.vnc/nltc278.corp.tcc.inet:5.log

# stop VNC server
vncserver -kill :5
Killing Xvnc process ID 23691
vi ~/.vnc/xstartup
# end line: comment out and add like follows
#exec /etc/X11/xinit/xinitrc
exec /usr/bin/gnome-session
# start with diplay number '5', screen resolution '1024x768', color depth '24'
vncserver :5 -geometry 1024x768 -depth 24

# launcher script
vi start_vnc.sh
# add following lines
#!bin/bash
vncserver -kill :5
vncserver :5 -geometry 1024x768 -depth 24

vi stop_vnc.sh
# add following lines
#!bin/bash
vncserver -kill :5

chmod +w *_vnc.sh
```

For other users, login then copy the bash script, `start_vnc.sh` and `stop_vnc.sh` from the user `baikang` to Home directory.

## Reference

* Fedora 25-System Administrators Guide: <https://docs.fedoraproject.org/en-US/Fedora/25/html/System_Administrators_Guide/ch-TigerVNC.html#configuring-vncserver>
* Configure VNC Server on Fedora 25: <https://www.server-world.info/en/note?os=Fedora_25&p=desktop&f=6>
* Fedora 25 Tigervnc displays Black screen: <https://stackoverflow.com/questions/42371319/fedora-25-tigervnc-displays-black-screen>
* TigerVNC: <http://tigervnc.org/>
* TigerVNC Release: <https://github.com/TigerVNC/tigervnc/releases>
* TigerVNC Binaries Release: <https://bintray.com/tigervnc/stable/tigervnc/1.8.0>