# How To Transfer File to GNS3

## The topology

![](./docs/topology.png) <br>

[download-gns3-project-here](./topology.gns3project) <br>

The idea is connect all node to get connected to our NAT. NAT is basically our GNS3 VM NAT connection to our localhost connection (internet included). To do that we can use Mikrotik-CHR to serve DHCP IP for each node.

### Mikrotik CHR

1. Connect to NAT

```bash
/ip dhcp-client
add interface=ether2 disabled=no comment="uplink to NAT"
/ip firewall nat
add chain=srcnat out-interface=ether2 action=masquerade comment="NAT eth2 firewall"
```

2. Mikrotik Static IP and DHCP Server

```bash
/ip address
add address=10.0.0.1/24 interface=ether1 comment="LAN Gateway"
/ip pool add name=pool-lan ranges=10.0.0.2-10.0.0.126
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.0.0.0/24 gateway=10.0.0.1 comment="LAN Subnet"
```

### Node

Run this:

```bash
ip addr flush dev eth0
udhcpc -i eth0
```

Result:

![](./docs/subnet-dhcp.png)

## File Transfer

It's very easy, just use `scp`. The syntax is:

```bash
scp <src_path> <dst_path>
```

And both `src_path` and `dst_path` can use SSH.

### From Windows to GNS3 VM

1. The file I want to transfer is [here](./src/windows/hello.txt)
2. Boot GNS3 VM and try to ssh. For me it's `gns3@192.168.17.129`

```bash
ssh gns3@192.168.17.129
```

Password is `gns3` (default)

![](./docs/ssh.png)

3. Try to copy the file to GNS3 VM like this:

```bash
scp <file_src_dest> gns3@<your_vm_ip>:/home/path/to/file/dest
```

For example I want to copy it to my `~/windows`. Then click `OK` in main menu and select `shell` then run this command

```bash
# will create /home/gns3/windows, because home is /home/gns3
mkdir -p ~/windows
```

to create the directory in the VM:

![](./docs/windows-dir.png)

4. Then I can copy the file like this:

```bash
# /to/file/dir is to your file folder, e.g. ./src/windows from this directory
cd /to/file/dir
scp ./hello.txt gns3@192.168.17.129:/home/gns3/windows/hello.txt
```

Result:
![](./docs/scp-win.png)

Check in the GNS3VM, result:

![](./docs/scp-win-lin.png)

Congratulations, you can transfer file to GNS3 VM. After that you can just forward the file to your GNS3 topology

### From GNS3VM to GNS3 Topology

1. Check the router IP address connected to NAT

```bash
/ip address print
```

![](./docs/nat-router.png)

So for me it's `192.168.122.231` in eth2. So that is NAT address, which is your GNS3 VM IP. You can transfer the file from router to GNS3 VM using for example for my case:

```bash
scp <file_path> gns3@192.168.122.231
```

So now every node is connected to Router and NAT.

2. To transfer to GNS3 instead, check the vm ip.

![](./docs/vm-ip.png)

So notice that our router IP is `192.168.122.231` live in `192.168.122.0` subnet, the same as `virbr0` in our VM at `192.168.122.1`. So the NAT translate like this:

| VM            | Topology (Router) |
| ------------- | ----------------- |
| 192.168.122.1 | 192.168.122.231   |

And for our router as well use NAT, it's:

| Router LAN | Router NAT Link |
| ---------- | --------------- |
| 10.0.0.1   | 192.168.122.231 |

Great we have the translation table. Notice it's impossible to send directly from VM to this private `10.0.0.0/24` subnet because no routing table here, just IP translation of NAT. It's also impossible to send without router, like e.g. using only switch because NAT only translates to 1 IP. That's why router here is mandatory.

3. Now we can transfer to our router first. In GNS3 VM, run this:

```bash
# remember you can test the ssh connection to router
scp ~/windows/hello.txt admin@192.168.122.231:hello.txt
```

Make sure that the router username is correct. My Default Mikrotik-CHR image is set to `admin` and blank password. Result:

![](./docs/vm-to-router.png)

4. Check in the router:

```bash
/file print
```

Result:

![](./docs/hello-in-router.png)

5. Now you can forward to each node. For example to my netics-pc `10.0.0.126` and my netics-pc-desktop is `10.0.0.125`. <br>

There's 2 way,

5.1. Easy way is to fetch from node, run this command from the node:

```bash
scp admin@10.0.0.1:hello.txt /root/hello.txt
```

Result:

![](./docs/fetch-from-node.png)

5.2. Hard way is to transfer from router, you need to install ssh server to the node. So basically your VM and router have it on every time you boot it. But for our netics-pc, we don't have that. So install it first:

```bash
# install openssh-server, if failed try using: apk update && apk upgrade && apk add --no-cache openssh-server
apk update && apk add openssh-server
```

Then setup for ssh:

```bash
ssh-keygen -A
cp /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub /root/
cat > /root/sshd_config << 'EOF'
Port 22
ListenAddress 0.0.0.0
HostKey /root/ssh_host_rsa_key
HostKey /root/ssh_host_ed25519_key
PidFile /root/sshd.pid
PermitRootLogin yes
PasswordAuthentication yes
Subsystem sftp internal-sftp
EOF
```

> [!NOTE]
> Change the password to `root` for example in my case.
>
> Use `passwd root` then write `root` twice to update the password.

But off course you cannot use scp in RouterOS lol. You can use `/tool fetch ...` like this:

```bash
# this is for upload (from router to anywhere else)
/tool fetch address=<IP_DEST> mode=sftp upload=yes user=<DEST_USERNAME> password=<DEST_PASSWORD> src-path=<src_path_file> dst-path=<dest_path>

# this is for download (from anywhere to router)
/tool fetch address=<IP_DEST> mode=sftp upload=no user=<SRC_USERNAME> password=<SRC_PASSWORD> src-path=<src_path_file> dst-path=<dest_path>
```

So for our case we can use:

```bash
# notice that all netics-pc default user is root, so home dir is /root btw.

# to netics-pc
/tool fetch address=10.0.0.126 mode=sftp upload=yes user=root password=root src-path=hello.txt dst-path=/root/hello.txt

# to netics-pc-desktop
/tool fetch address=10.0.0.125 mode=sftp upload=yes user=root password="" src-path=hello.txt dst-path=/root/hello.txt
```

## Troubleshooting

1. No write access. So Scp basically try to gain write access to the filepath you specified. If you put wrong username that has no write access, the transfer will failed. For example, here I'm trying to write using hostname instead of `root` default user. The error is like this:

![](./docs/troubleshoot/no-write-access.png)

So make sure you put the right credential and write access to host. The similar error is `authentication failed` or something like that.

2. Any more question? Create an Issue!

---

**Ahmad Fakhrul Bawani, 2026**
