### 01. In what file can you find the installed version of your Debian?

**Answer**

`/etc/debian_version`

### 02. What command can you use to rename your system?

**Answer**

`hostname new_name`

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

> `df` — report file system disk space usage.

> `-h`, `--human-readable` — Print sizes in powers of 1024 (e.g., 1023M).

> `--total` — Elide all entries insignificant to available space, and produce a grand total.

### 12. Figure out the exact size of each folder of /var

**Answer**

`du -sh /var/*`

_Explanation_

> `du` — estimate file space usage.

> Summarize disk usage of each FILE, recursively for directories.

> `-s`, `--summarize` — Display only a total for each argument.

> `-h`, `--human-readable` — Print sizes in human readable format (e.g., 1K 234M 2G).

**Alternative answers**

`du -hd0 /var/*`

`du -h --max-depth=0 /var/*`

_Explanation_

> `-d`, `--max-depth=N` — Print the total for a directory (or file, with `--all`) only if it is N or fewer levels below the command line argument; `--max-depth=0` is the same as `--summarize`.

### 13. Name the command that find currently running processes.

**Answer**

`ps aux`

### 14. Run the ‘tail -f /var/log/syslog‘ command in background.

**Answer**

`tail -f /var/log/syslog &`

_Explanation_

[Running Bash Commands in the Background the Right Way [Linux]](https://www.maketecheasier.com/run-bash-commands-background-linux/):
>If you want to push a command into the background, using & at the end is an easy way to do that. It comes with a catch, though. Using & doesn’t disconnect the command away from you; it just pushes it in the background so you can continue using a terminal.
>```
>command &
>```
>When the terminal session is closed, the command ends. Using & is good if you need to push something off for a bit, but don’t expect it to continue forever.

### 15. Find the command that kills the background command’s process.

**Answer**

`pkill tail`

_Explanation_

The `pkill` command allows to kill a program by specifying the full name or partial name.

**Alternative answer**

`kill %<job number>`

_Explanation_

Instead of `<job number>` we need to place job number of process, which we want to kill.

**Alternative answer**

`kill <PID>`

_Explanation_

[How do I run a Unix process in the background?](https://kb.iu.edu/d/afnz):
>You can kill a background process by entering:
>```
>kill PID
>```
>Replace PID with the process ID of the job. If that fails, enter the following:
>```
>kill -KILL PID
>```

[kill(1) - Linux man page](https://linux.die.net/man/1/kill):
>The command kill sends the specified signal to the specified process or process group. If no signal is specified, the TERM signal is sent. The TERM signal will kill processes which do not catch this signal. For other processes, it may be necessary to use the KILL (9) signal, since this signal cannot be caught.

If we want to do it this way, first of all we need to know PID of process. `jobs -l` will help us.

[Linux 2.6 - man page for jobs (linux section 1)](https://www.unix.com/man-page/linux/1/jobs/):

>`jobs` — display status of jobs in the current session.

>`-l` — Provide more information about each job listed. This information shall include the job number, current job, process group ID, state, and the command that formed the job.

### 16. Find the service which makes it possible to run specific tasks following a regular schedule.

**Answer**

`cron`

_Explanation_

`man cron`:

> `cron` — daemon to execute scheduled commands.

### 17. Find the command which gives the list of firewall rules.

**Answer**

`iptables -L`

_Note_

You must be root to run this command.

_Explanation_

[iptables(8) - Linux man page](https://linux.die.net/man/8/iptables):

> `iptables` — administration tool for IPv4 packet filtering and NAT.

> `-L`, `--list [chain]` — List all rules in the selected chain. If no chain is selected, all chains are listed.

### 18. With the previous command, authorize only IP addresses from 10.0.0.0/8 to connect to your system.

**Answer**

```
iptables -A INPUT -s 10.0.0.0/8 -j ACCEPT
iptables -A OUTPUT -d 10.0.0.0/8 -j ACCEPT
```

### 19. With the previous command, forbid all others.

**Answer**

```
iptables -P INPUT DROP
iptables -P OUTPUT DROP
```
