Linux DevOps Interview Questions and Answers
=




## 1. What is Linux?

**Answer:**
Linux is an **open-source operating system** based on Unix that is widely used for servers, cloud, and DevOps environments.

---

## 2. What is the Linux Kernel?

**Answer:**
The **kernel is the core of the Linux OS** that manages hardware resources like CPU, memory, and devices.

---

## 3. What is the root user?

**Answer:**
The **root user is the superuser** with full administrative privileges in Linux.

---

## 4. What is a shell?

**Answer:**
A **shell is a command-line interface** used to interact with the Linux operating system.

Example: `bash`, `zsh`.

---

## 5. What is the difference between `cp` and `mv`?

**Answer:**

* `cp` → copies files
* `mv` → moves or renames files

---

## 6. What does `pwd` command do?

**Answer:**
`pwd` shows the **current working directory**.

---

## 7. What is the use of `grep`?

**Answer:**
`grep` is used to **search for specific text inside files**.

Example:

```bash
grep error app.log
```

---

## 8. What is `chmod`?

**Answer:**
`chmod` is used to **change file permissions**.

Example:

```bash
chmod 755 script.sh
```

---

## 9. What is `chown`?

**Answer:**
`chown` changes the **file owner and group**.

Example:

```bash
chown user:group file.txt
```

---

## 10. What are file permissions in Linux?

**Answer:**
There are **three types of permissions**:

* Read (r)
* Write (w)
* Execute (x)

For:

* Owner
* Group
* Others

---

# 📂 File & Directory Questions

## 11. How do you create a directory?

```bash
mkdir folder
```

---

## 12. How do you delete a directory?

```bash
rm -rf folder
```

---

## 13. How do you view file content?

Commands:

* `cat`
* `less`
* `more`

Example:

```bash
cat file.txt
```

---

## 14. How do you find files in Linux?

```bash
find / -name file.txt
```

---

## 15. How do you check disk usage?

```bash
df -h
```

---

## 16. How do you check folder size?

```bash
du -sh folder
```

---

## 17. How do you monitor logs in real time?

```bash
tail -f app.log
```

---

## 18. What does `touch` command do?

Creates an **empty file**.

```bash
touch file.txt
```

---

## 19. What is `head` command?

Shows the **first 10 lines of a file**.

---

## 20. What is `tail` command?

Shows the **last lines of a file**.

---

# ⚙️ Process Management

## 21. How do you see running processes?

```bash
ps -ef
```

---

## 22. What is `top` command?

Shows **CPU, memory, and running processes in real time**.

---

## 23. How do you stop a process?

```bash
kill PID
```

---

## 24. What is a PID?

PID = **Process ID** of a running process.

---

## 25. How do you kill all processes by name?

```bash
pkill process_name
```

---

# 💾 Memory & Disk

## 26. How do you check memory usage?

```bash
free -m
```

---

## 27. What does `df -h` show?

Displays **disk space usage in human-readable format**.

---

## 28. What does `du` command do?

Shows **file or directory size**.

---

# 🌐 Networking

## 29. How do you check network connectivity?

```bash
ping google.com
```

---

## 30. How do you check open ports?

```bash
netstat -tulnp
```

or

```bash
ss -tulnp
```

---

## 31. How do you check IP address?

```bash
ip a
```

---

## 32. What is SSH?

SSH allows **secure remote login to a server**.

Example:

```bash
ssh user@server-ip
```

---

# ⚙️ Services

## 33. How do you check service status?

```bash
systemctl status nginx
```

---

## 34. How do you start a service?

```bash
systemctl start nginx
```

---

## 35. How do you stop a service?

```bash
systemctl stop nginx
```

---

## 36. How do you enable service on boot?

```bash
systemctl enable nginx
```

---

# 📦 File Compression

## 37. How do you compress files?

```bash
tar -cvf backup.tar folder
```

---

## 38. How do you extract tar file?

```bash
tar -xvf backup.tar
```

---

# 🔄 Automation

## 39. What is cron?

Cron is used to **schedule tasks automatically**.

---

## 40. How do you edit cron jobs?

```bash
crontab -e
```

---

# 🌍 DevOps Related

## 41. What is a log file?

A **log file stores system or application events**.

Example:
`/var/log/messages`

---

## 42. Why is Linux important in DevOps?

Because **most servers, containers, and cloud platforms run on Linux**.

---

## 43. What is `/etc` directory?

Stores **configuration files**.

---

## 44. What is `/var` directory?

Stores **logs and variable data**.

---

## 45. What is `/home` directory?

Contains **user home directories**.

---

## 46. What is `/tmp` directory?

Used for **temporary files**.

---

## 47. What is `sudo`?

Allows a user to **run commands with root privileges**.

Example:

```bash
sudo yum install nginx
```

---

## 48. What is `history` command?

Shows **previously executed commands**.

---

## 49. What is `alias`?

Creates a **shortcut for commands**.

Example:

```bash
alias ll='ls -l'
```

---

## 50. What is `uptime` command?

Shows **how long the system has been running**.

---

# ⭐ MOST IMPORTANT FOR DEVOPS INTERVIEWS

Remember these commands strongly:

* `grep`
* `tail -f`
* `find`
* `chmod`
* `chown`
* `systemctl`
* `top`
* `df -h`
* `du -sh`
* `crontab`

---

