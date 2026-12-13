# System Monitoring and Log Management

## Objective

Learn how to monitor system performance, manage logs, check disk usage and configure automated email alerts in Linux.

## Environment

- Operating System: Ubuntu Server
- Virtualisation: Vagrant
- Monitoring Tools: htop, df, du
- Log Management: logrotate, grep
- Automation: cron
- Email Service: Postfix

## Steps

### 1. Monitor System Performance

Use `htop` to monitor CPU, memory and process usage.

```bash
sudo apt update
sudo apt install htop
htop
```

### 2. Check Disk Usage

Use `df` and `du` to check filesystem and directory disk usage.

```bash
df -h
du -sh /home
```

- `df -h` displays filesystem disk usage in human-readable format.
- `du -sh /home` displays the total size of the `/home` directory.

![Screenshot-1](Screenshot-1.png)

### 3. Set Up Log Rotation

Configure log rotation for a custom log file, such as `/var/log/myapp.log`.

Create a logrotate configuration file:

```bash
sudo nano /etc/logrotate.d/myapp
```

Add the following configuration:

```bash
/var/log/myapp.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    create 0640 root adm
}
```

This configuration:

- Rotates logs daily.
- Ignores missing log files.
- Keeps seven rotated logs.
- Compresses older logs.
- Does not rotate empty logs.
- Creates a new log file with specified permissions.

### 4. Analyze System Logs

Use `grep` to search for errors and warnings in system logs.

Search for errors:

```bash
sudo grep -i "error" /var/log/syslog
```

Search for warnings:

```bash
sudo grep -i "warning" /var/log/syslog
```

![Screenshot-2](Screenshot-2.png)

### 5. Set Up Automated Disk Usage Alerts

Use `cron`, `awk` and `mail` to send email alerts when disk usage exceeds 90%.

Open the root crontab:

```bash
sudo crontab -e
```

Add the following cron job:

```bash
*/10 * * * * df -hP | awk 'NR>1 && $5+0 > 90 {print $1, $5}' | while read line; do echo "WARNING: Disk usage is above 90% on $line" | mail -s "Disk Usage Alert" vagrant; done
```

This cron job:

- Runs every 10 minutes.
- Checks filesystem disk usage.
- Identifies filesystems exceeding 90%.
- Sends an email alert to the `vagrant` user.

Verify the cron job:

```bash
sudo crontab -l
```

![Screenshot-3](Screenshot-3.png)

### 6. Configure and Test Postfix Email

Install and configure Postfix:

```bash
sudo apt update
sudo apt install postfix mailutils
```

Check Postfix status:

```bash
sudo postfix status
```

Send a test email:

```bash
echo "Disk monitoring test successful" | mail -s "Disk Alert Test" vagrant
```

Read received emails:

```bash
mail
```

Exit the mail program:

```bash
q
```

### 7. Verify Cron Service

Check whether the cron service is running:

```bash
sudo systemctl status cron
```

Expected output:

```text
Active: active (running)
```

Check cron execution logs:

```bash
sudo grep CRON /var/log/syslog
```

![Screenshot-4](Screenshot-4.png)

## Skills Demonstrated

- Linux system performance monitoring
- CPU and memory monitoring using htop
- Disk usage analysis using df and du
- Log rotation configuration
- System log analysis using grep
- Text processing using awk
- Cron job scheduling
- Postfix email configuration
- Automated email notifications
- Linux service management using systemctl

## Conclusion

Successfully completed a practical Linux system monitoring and log management exercise using Ubuntu Server in a Vagrant virtual machine.

Configured system monitoring tools, explored log rotation, analysed system logs, monitored filesystem usage and created automated email alerts using cron and Postfix.

The cron service was verified as active, the scheduled disk-monitoring command was observed executing, and local email delivery was successfully tested.

**Note:** Local email delivery was verified. External email delivery was not tested.