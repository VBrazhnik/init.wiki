### 01. In what file can you find the installed version of your Debian?

**Answer**

`/etc/debian_version`

### 02. What command can you use to rename your system?

**Answer**

`hostname <new_name>`

_Explanation_

`man hostname`:

> Hostname is used to display the system's DNS name, and to display or set its hostname or NIS domain name.

### 03. What file has to be modified to make it permanent?

**Answer**

`/etc/hostname`

### 04. What command gives you the time since your system was last booted?

**Answer**

`uptime`

_Explanation_

`man uptime`:

> uptime gives a one line display of the following information. The current time, how long the system has been running, how many users are currently logged on, and the system load averages for the past 1, 5, and 15 minutes.

### 05. Name the command that determines the state of the SSH service.

**Answer**

`service ssh status`

_Tip_

Install SSH server:

`apt-get install openssh-server`

### 06. Name the command that reboots the SSH service.

**Answer**

`service ssh restart`

### 07. Figure out the PID of the SSHD service.

**Answer**

`cat /var/run/sshd.pid`

### 08. What file contains the RSA keys that are authorized to connect via SSH?

**Answer**

`~/.ssh/authorized_keys`

_Explanation_

The file contains public keys for public key authentication.

### 09. What command lets you know who is connected to the System?

**Answer**

`who`

_Explanation_

`man who`:

> Print information about users who are currently logged in.

### 10. Name the command that lists the partition tables of external devices?

**Answer**

`fdisk -l`

_Explanation_

`man fdisk`:

> `-l`, `--list` — List the partition tables for the specified devices and then exit. If no devices are given, those mentioned in /proc/partitions (if that exists) are used.

### 11. Name the command that displays the available space left on the system?

**Answer**

`df -h --total`

_Explanation_

`man df`:

> df — report file system disk space usage.

> `-h`, `--human-readable` — Print sizes in powers of 1024 (e.g., 1023M).

> `--total` — Elide all entries insignificant to available space, and produce a grand total.

