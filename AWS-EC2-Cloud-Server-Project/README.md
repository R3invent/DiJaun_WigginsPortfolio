
# AWS EC2 - Cloud Server Deployment and Configuration

## Project Overview

This project demonstrates hands-on experience deploying
and configuring a Linux virtual server using Amazon Web
Services (AWS) Elastic Compute Cloud (EC2).

The objective is to gain practical experience with cloud
infrastructure, Linux administration, network security,
and remote server connectivity.

## Project Objectives

- Launch an Amazon EC2 instance.
- Configure an Ubuntu Linux environment.
- Configure AWS security groups.
- Establish secure SSH connectivity.
- Perform Linux administration exercises.
- Monitor cloud infrastructure resources.
- Apply basic AWS security best practices.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu Linux
- AWS Security Groups
- SSH
- Linux Command Line
- Amazon CloudWatch
- GitHub

## Project Architecture

Windows Computer
       |
       | SSH Connection
       |
AWS Cloud
       |
Amazon EC2 Instance
       |
Ubuntu Linux Server

## Hands-On Labs

### Lab 1: EC2 Instance Deployment
Launch and configure an Ubuntu Linux EC2 instance.


# Lab 01 - EC2 Instance Information

## Objective
Learn how to inspect an Ubuntu Linux EC2 instance
using basic Linux commands.

## Environment
- Cloud Provider: Amazon Web Services
- Service: Amazon EC2
- Operating System: Ubuntu Linux
- Connection: SSH
- Local Computer: Windows

## Task 1: Identify Current User

Command:
```bash
whoami
```

Result:

ubuntu 


Explanation:
This command identifies the currently logged-in
Linux user.

## Task 2: Identify Operating System

Command:
```bash
cat /etc/os-release
```

Result:
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo

Explanation:
This command displays information about the
installed Linux distribution and version.

## Task 3: Identify Server Hostname


# Lab 01 - EC2 Instance Information

## Project Overview
This lab demonstrates basic Linux system administration
using an Ubuntu Linux virtual server deployed through
Amazon Web Services (AWS) EC2.

## Environment
- Cloud Provider: Amazon Web Services
- Cloud Service: Amazon EC2
- Operating System: Ubuntu 26.04.1 LTS
- Linux User: ubuntu
- Connection Method: SSH
- Hostname: ip-172-31-22-84

## Objective
Learn how to inspect a Linux EC2 instance using
basic Linux command-line utilities.

---

## Task 1: Identify Current User

Command:
```bash
whoami
```

Result:
```text
ubuntu
```

Explanation:

The whoami command identifies the currently logged-in
Linux user. The result confirms that I accessed the
server using the default Ubuntu account.

## Task 2: Identify Operating System

Command:
```bash
cat /etc/os-release
```

Results:
```text
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
```

Explanation:

The /etc/os-release file provides information about
the installed Linux distribution.

This confirmed that my EC2 instance is running
Ubuntu 26.04.1 LTS, based on the Debian Linux family.

## Task 3: Identify Server Hostname

Command:
```bash
hostname
```

Result:
```text
ip-172-31-22-84
```

Explanation:

The hostname command displays the system's assigned
hostname. This helps administrators identify
individual servers within a network environment.

## Task 4: Check System Uptime

Command:
```bash
uptime
```

Result:
```text
18:42:14 up 11 min, 1 user,
load average: 0.01, 0.03, 0.04
```

Explanation:

The uptime command displays how long the server
has been operating, the number of logged-in users,
and system load averages.

The server had been running for approximately
11 minutes when this command was executed.

## Task 5: Check Available Disk Space

Command:
```bash
df -h
```

Root filesystem results:
```text
Filesystem  Size  Used  Avail  Use%  Mounted on
/dev/root   6.7G  2.0G  4.7G   31%   /
```

Explanation:

The df -h command displays filesystem storage
capacity in human-readable units.

The root filesystem had:
- Total capacity: 6.7 GB
- Used storage: 2.0 GB
- Available storage: 4.7 GB
- Storage utilization: 31%

The output also displayed temporary filesystems
and boot partitions.

## Skills Practiced

- Linux command-line operations
- Operating system identification
- Server hostname identification
- System uptime monitoring
- Disk space monitoring
- Basic cloud server administration

## What I Learned

This exercise introduced me to several fundamental
Linux commands used in server administration.

I learned how to identify the current user, determine
the installed operating system, inspect server
information, check system uptime, and monitor
available disk space.

These commands are useful when performing routine
system administration and troubleshooting tasks.

## Conclusion

Successfully connected to an Ubuntu EC2 instance
and executed five Linux commands to inspect
system configuration and resource utilization.

This lab established a foundation for additional
Linux administration and AWS cloud infrastructure
exercises.




### Lab 2: Security Group Configuration
Configure inbound and outbound network access.
ubuntu@ip-172-31-22-84:~$ pwd
/home/ubuntu
ubuntu@ip-172-31-22-84:~$ ls -la
total 28
drwxr-x--- 4 ubuntu ubuntu 4096 Nov 30 18:40 .
drwxr-xr-x 3 root   root   4096 Nov 30 18:30 ..
-rw-r--r-- 1 ubuntu ubuntu  220 Feb 13  2026 .bash_logout
-rw-r--r-- 1 ubuntu ubuntu 3771 Feb 13  2026 .bashrc
drwx------ 2 ubuntu ubuntu 4096 Nov 30 18:40 .cache
-rw-r--r-- 1 ubuntu ubuntu  807 Feb 13  2026 .profile
drwx------ 2 ubuntu ubuntu 4096 Nov 30 18:30 .ssh
ubuntu@ip-172-31-22-84:~$ mkdir aws-lab
ubuntu@ip-172-31-22-84:~$ cd aws-lab
ubuntu@ip-172-31-22-84:~/aws-lab$ touch hello-aws.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ ls -l
total 0
-rw-rw-r-- 1 ubuntu ubuntu 0 Nov 30 18:48 hello-aws.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ echo "My first AWS EC2 project" > hello-aws.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ cat hello-aws.txt
My first AWS EC2 project

### Lab 3: SSH Remote Connectivity
Establish a secure connection from Windows to Ubuntu.

ubuntu@ip-172-31-22-84:~/aws-lab$ whoami
ubuntu
ubuntu@ip-172-31-22-84:~/aws-lab$ id
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),4(adm),24(cdrom),27(sudo),30(dip),102(lxd)
ubuntu@ip-172-31-22-84:~/aws-lab$ sudo adduser labuser
New password:
Retype new password:
passwd: password updated successfully
Changing the user information for labuser
Enter the new value, or press ENTER for the default
        Full Name []:
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n] Y
ubuntu@ip-172-31-22-84:~/aws-lab$ touch security-test.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ ls -l security-test.txt
-rw-rw-r-- 1 ubuntu ubuntu 0 Nov 30 18:55 security-test.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ chmod 640 security-test.txt
ubuntu@ip-172-31-22-84:~/aws-lab$ ls -l security-test.txt
-rw-r----- 1 ubuntu ubuntu 0 Nov 30 18:55 security-test.txt

### Lab 4: Linux System Administration
Practice Linux commands, user management,
file permissions, and system monitoring.

ubuntu@ip-172-31-22-84:~/aws-lab$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 06:ff:cc:ad:47:6b brd ff:ff:ff:ff:ff:ff
    altname enp0s5
    altname enx06ffccad476b
    inet 172.31.22.84/20 metric 100 brd 172.31.31.255 scope global dynamic ens5
       valid_lft 1996sec preferred_lft 1996sec
    inet6 fe80::4ff:ccff:fead:476b/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
ubuntu@ip-172-31-22-84:~/aws-lab$ ip route
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.22.84 metric 100
172.31.0.2 via 172.31.16.1 dev ens5 proto dhcp src 172.31.22.84 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.22.84 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.22.84 metric 100
ubuntu@ip-172-31-22-84:~/aws-lab$ ping -c 4 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=57 time=1.27 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=57 time=1.24 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=57 time=1.22 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=57 time=1.24 ms

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 1.221/1.242/1.267/0.016 ms
ubuntu@ip-172-31-22-84:~/aws-lab$ getent hosts aws.amazon.com
2600:9000:2873:1800:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:d400:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:aa00:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:d000:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:fe00:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:600:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:4400:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
2600:9000:2873:2a00:1c:a813:8500:93a1 dr49lng3n1n2s.cloudfront.net aws.amazon.com tp.8e49140c2-frontier.amazon.com
ubuntu@ip-172-31-22-84:~/aws-lab$ hostname -I
172.31.22.84

### Lab 5: AWS Cloud Monitoring
Review EC2 instance status checks and CloudWatch metrics.

ubuntu@ip-172-31-22-84:~/aws-lab$ top
top - 18:59:58 up 29 min,  1 user,  load average: 0.00, 0.00, 0
Tasks: 112 total,   1 running, 111 sleeping,   0 stopped,   0 z
%Cpu(s):  0.0 us,  0.2 sy,  0.0 ni, 99.8 id,  0.0 wa,  0.0 hi,
MiB Mem :    908.6 total,    326.4 free,    314.0 used,    377.
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    594.

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM
      1 root      20   0   25272  16100  10952 S   0.0   1.7
      2 root      20   0       0      0      0 S   0.0   0.0
      3 root      20   0       0      0      0 S   0.0   0.0
      4 root       0 -20       0      0      0 I   0.0   0.0
      5 root       0 -20       0      0      0 I   0.0   0.0
      6 root       0 -20       0      0      0 I   0.0   0.0
      7 root       0 -20       0      0      0 I   0.0   0.0
      8 root       0 -20       0      0      0 I   0.0   0.0
     10 root       0 -20       0      0      0 I   0.0   0.0
     11 root      20   0       0      0      0 I   0.0   0.0
     12 root      20   0       0      0      0 I   0.0   0.0
     13 root       0 -20       0      0      0 I   0.0   0.0
     14 root      20   0       0      0      0 S   0.0   0.0
     15 root      20   0       0      0      0 I   0.0   0.0
     16 root      20   0       0      0      0 S   0.0   0.0
     17 root      20   0       0      0      0 S   0.0   0.0
     18 root      rt   0       0      0      0 S   0.0   0.0
     19 root      20   0       0      0      0 S   0.0   0.0
     20 root     -51   0       0      0      0 S   0.0   0.0
     21 root      20   0       0      0      0 S   0.0   0.0
     22 root      20   0       0      0      0 S   0.0   0.0
     23 root     -51   0       0      0      0 S   0.0   0.0
     24 root      rt   0       0      0      0 S   0.0   0.0
     25 root      20   0       0      0      0 S   0.0   0.0
     27 root       0 -20       0      0      0 I   0.0   0.0
ubuntu@ip-172-31-22-84:~/aws-lab$ free -h
               total        used        free      shared  buff/cache   available
Mem:           908Mi       313Mi       326Mi       2.7Mi       377Mi       594Mi
Swap:             0B          0B          0B
ubuntu@ip-172-31-22-84:~/aws-lab$ df -h
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.0G  4.7G  31% /
tmpfs            455M     0  455M   0% /dev/shm
tmpfs            182M  896K  181M   1% /run
efivarfs         128K  3.1K  120K   3% /sys/firmware/efi/efivars
none             1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs            455M     0  455M   0% /tmp
none             1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
/dev/nvme0n1p13  989M   98M  824M  11% /boot
/dev/nvme0n1p15  105M  6.3M   99M   7% /boot/efi
none             1.0M     0  1.0M   0% /run/credentials/systemd-networkd.service
none             1.0M     0  1.0M   0% /run/credentials/serial-getty@ttyS0.service
none             1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs             91M  8.0K   91M   1% /run/user/1000
ubuntu@ip-172-31-22-84:~/aws-lab$ uptime
 19:00:19 up 29 min,  1 user,  load average: 0.00, 0.00, 0.00

## Security Considerations

- Restricted SSH access to my own public IP address.
- Used SSH key-based authentication.
- Avoided exposing private keys and credentials.
- Reviewed AWS security group configurations.
- Monitored cloud resource usage.

## Project Results

Document completed labs, screenshots, troubleshooting
experiences, and lessons learned here.

## Skills Demonstrated

- AWS Cloud Infrastructure
- EC2 Instance Management
- Linux Administration
- SSH Connectivity
- Network Security
- Cloud Monitoring
- Technical Documentation

## Author

Aspiring Cloud Support Engineer
CompTIA Security+ Certified
B.S. Cloud Computing - AWS Track
