# Services

A system runs interactive processes that receive input from and provide results to users. And it also runs batch processes called system services that fill system management roles and provide support for already running processes.

We look into how services are started and managed by the system and how the administrative user can create add new system services and troubleshoot their functionality.

## Contents

* processes and services, daemons
* service/daemon definitions, roles
* interacting with services: logging, signals, configuration files
* local services vs. remote services
* service managers
* cron, atd
* logging services (rsyslog), GUI services (GDM), update service, network configuration service, time services (NTP)
* monitoring services
* systemd, supervisor, xinetd
* /etc/init.d/ vs. service vs. systemctl
* systemd units
* [excellent article on systemd and systemctl](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
* [systemd vs supervisord](https://ege.dev/post/systemd-vs-supervisor/)
* [systemd vs supervisord - answer](https://askubuntu.com/a/1025003/678734)
* SSH, ssh, scp, ssh-copy-id, sshd
* [SSL Test](https://www.ssllabs.com/ssltest/)
* VPN, proxy
* firewalls, iptables

## Demos

* systemd

```
service --status-all
systemctl
systemctl list-units --type=service
systemctl --type=service
systemctl list-units  --type=service  --state=running
systemctl --type=service
systemctl status ssh.service
systemctl status cron.service
systemctl cat ssh.service
systemctl cat cron.service
journalctl -u cron.service
journalctl -f
journalctl -b
systemctl show ssh.service
systemctl list-dependencies sshd.service
sudo systemctl edit ssh
sudo systemctl edit ssh --full
journalctl --list-boots
journalctl --since 09:00 --until "1 hour ago"
journalctl --since yesterday
journalctl --since yesterday -u ssh.service
journalctl --since 04:00 --until "1 hour ago" -u ssh.service -o json-pretty
```

* cron, at

```
crontab -e
crontab -l
cat /etc/crontab
ls /etc/cron.daily

echo 'touch /home/razvan/a.txt' | at now + 1 minute
atq
```

* remote services

```
netstat -tlpn
netstat -tpn
netstat -ulpn
ss -tlpn
ss -tpn
ss -ulpn
netcat -l -p 5000
netcat <IP> 5000
echo "" | openssl s_client -showcerts -connect github.com:443
```

* network discovery

```
ping
traceroute
sudo nmap -sP <network_ID>
sudo nmap -sS -sV -O -p 1-1024 <target_IP_address>
ip n
```

## Tasks

### systemd

Create a persistent alias named `lsrun` that prints all services running under systemd.

Check out [this script](https://github.com/systems-cs-pub-ro/lab-infrastructure/blob/master/install/disable-apt-unattended). What does it do? Why would we use it?

Create a systemd services that sleeps indefinitely. Follow [this tutorial](https://docs.fedoraproject.org/en-US/quick-docs/understanding-and-administering-systemd/#creating-new-systemd-services).

Enter the `syslog/` folder. Check the `my_syslog_test.c` file and compile it using `make`. Run the resulting executable: `./my_syslog_test`. Check the systemd logs.

Run the command
```
logger mumu
```
Check the systemd logs.

## SSH

Connect through SSH from `student@tom` to `student@jerry` and viceversa.

Create an SSH private/public key in `student@tom` and one in `student@jerry` and configure them to allow public key authentication in both directions.

Use `scp` on `student@tom` to download a file from and upload a file to `student@jerry`.

### Network Connectivity

We want to make a connection between the two VMs. The interfaces `enp0s9` in each virtual machine (`tom` and `jerry`) are virtually connected.

Add the address `4.4.4.1/24` to the `enp0s9` on `tom` and the address `4.4.4.2/24` to the `enp0s9` on `jerry`. Put the interfaces up and use `ping` to see if a connection is enabled.

We will use the `enp0s9`-based connection between `tom` and `jerry` for the scenarios below.

Please bear in mind the following **common pitfalls** when doing network configuration:
  * configuring the IP address on the interface but omitting the network mask (i.e. using `4.4.4.1` without using `/24`)
  * configuring IP addresses but using differing masks on connected peers
  * configuring the IP address on the interface but omitting to put the interface up
  * configuring multiple IP addresses on the interface when only one is required

### Firewall

More than netcat we can run a web server. Run a web server on `tom` using the command:
```
python3 -m http.server
```

The use `wget` to get the main web page from `jerry`.

Use `iptables` on `tom` to prevent `jerry` from connecting to the HTTP server.

Use `iptables` on `tom` to prevent SSH connections from `jerry` on port 22. Configure the SSH daemon on `jerry` to listen for connections on port `2222`.
