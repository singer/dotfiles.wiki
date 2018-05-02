## networking restart ubuntu 16.04 ip address is kept
Please be aware that at least on Ubuntu Server 16.04, you need to use the ip command to flush the interface address before restarting networking, otherwise changes in the interfaces file will not take effect:  
`sudo ip addr flush interface-name`
https://askubuntu.com/questions/333063/restart-network-interface-after-editing-etc-network-interfaces/333100

## TCPDUMP AS DAEMON
http://www.alexlinux.com/run-tcpdump-in-daemon-mode/

## SCAPY read Pcap
https://incognitjoe.github.io/reading-pcap-with-scapy.html

## SYSTEMD uint for docker-compose
https://github.com/docker/compose/issues/4266

## SYSTEMD unit
https://www.digitalocean.com/community/questions/convert-run-at-startup-script-from-upstart-to-systemd-for-ubuntu-16
systemctl enable my_systemd_script.service

## LOGS
https://unix.stackexchange.com/questions/20399/view-stdout-stderr-of-systemd-service

sudo journalctl -f -u myapp

##  DOCKER COMPOSE REFERENCE
https://github.com/docker/compose/tree/17682c58db8986f1d1492559d72b3960b86f5f05/docs/reference
https://docs.docker.com/compose/reference/down/


## ROUTING ON TWO GATEWAYS
https://unix.stackexchange.com/questions/22770/two-interfaces-two-addresses-two-gateways


## LOG ROTATION
https://www.youtube.com/watch?v=DrfBU9nBeoE&index=1&list=LLTQm-2f-p4mxxvDGqUdorFQ
https://stackoverflow.com/questions/25485047/hourly-rotation-of-files-using-logrotate
https://linux.die.net/man/8/logrotate
sample file
/var/log/tcpdump/*.pcap {
  copytruncate
  rotate 80
  size 100k
  extension .pcap
  compress
}


Need to edit /etc/crontab to add minutly crons
Need to create /etc/cron.min
Need to copy /etc/cron.daily/logrotate /etc/cron.min/

TCPDUMP writes its output in binnary format so logroate wont work

TCPDUMP with flags -W and -C (number of rotating files and file size in MB) wants to write /tmp only
This is problem wit apparmor we need to insall and do

 325  apt-get install apparmor-utils
  326  aa-complain /usr/sbin/tcpdump



#run S_COMM server only mapping vtrunkd port to host port
docker run -dit --privileged=true -p 6000:6000 s-comm-img:latest bash -c "/sbin/vtrunkd -s -f /etc/vtrunkd.conf -P 6000;/bin/bash"



## TEST FORWARDING of packets thgrought tun1
ping 148.251.238.22

% ssh singer@148.251.238.22
singer@148.251.238.22's password:

singer@poledance:~$ echo $SSH_CLIENT
166.137.176.71 62770 22

sudo ip route add 148.251.238.22/32 dev tun1

ping 148.251.238.22

echo singer@poledance:~$ echo $SSH_CLIENT
54.153.125.235 58552 22


## SSH REMOTE FORWARDING 
ssh -R 8080:localhost:80 public.example.com
https://www.ssh.com/ssh/tunneling/example
https://blog.kylemanna.com/linux/ssh-reverse-tunnel-on-linux-with-systemd/


## SSHFS
https://www.hiroom2.com/2017/08/04/ubuntu-1604-sshfs-en/


### TESTENV
S_COMM_IP=148.251.238.22 CARPC_INTERFACE=enp2s0 docker-compose -f c-comm-prod.yml up

### MASQUERADE
Where wlp3s0 - interface with internet
```
iptables -t nat -A POSTROUTING -o wlp3s0 -j MASQUERADE
iptables -A FORWARD -i wlp3s0 -o enp0s25 -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i enp0s25 -o wlp3s0 -j ACCEPT
```