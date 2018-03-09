### How to enable CTRL ALT BACKSPACE to kill X server
```
sudo dpkg-reconfigure keyboard-configuration 
```

https://askubuntu.com/questions/367983/how-do-i-enable-ctrl-alt-backspace-to-kill-the-x-server
## Execute X server commands remotely
I'm not usgin gdm, xdm or anything like this. Just pure X

### Server
```
xinit -- :1 vt1 -listen tcp
```
When launched
```
xhost +
```

### Client
```
DISPLAY=192.168.11.112:1 xterm
```

### LINKS
https://unix.stackexchange.com/questions/44818/how-can-i-connect-to-a-remote-x-server-without-ssh  
https://askubuntu.com/questions/34657/how-to-make-x-org-listen-to-remote-connections-on-port-6000  
https://bbs.archlinux.org/viewtopic.php?id=193953  
https://bbs.archlinux.org/viewtopic.php?id=199819  
https://wiki.archlinux.org/index.php/Xinit  

### XServer multiple outputs
xrandr --output VGA1 --right-of LVDS1
xrandr --output DP-1-1 --auto --left-of LVDS1

### XDMCP
https://wiki.archlinux.org/index.php/XDMCP
https://unix.stackexchange.com/questions/205008/configure-xdm-to-accept-remote-logins
http://en.tldp.org/HOWTO/XDMCP-HOWTO/procedure.html
