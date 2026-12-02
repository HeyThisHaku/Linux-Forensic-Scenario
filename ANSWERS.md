# Instructor Answer Key — Operation Shadow Telemetry

> **For Instructor Use Only.** Exact forensic commands and expected answers for all 12 investigation questions.

---

### 1. Previous Hostname
- **Answer:** `prod-web-01`
- **Command:**
  ```bash
  zcat /var/log/syslog.2.gz | head
  grep -i "Changed host name" /var/log/syslog.1
  ```

### 2. Rogue Account & Privileged Groups
- **Answer:** Username `svc_backup`, UID `1005`, groups `sudo` and `adm`.
- **Commands:**
  ```bash
  cat /etc/passwd | column -t -s :
  cat /etc/group | grep -E "sudo|adm"
  grep useradd /var/log/auth.log
  ```

### 3. Sudoers Persistence
- **Answer:** `/etc/sudoers.d/99-svc-backup` (`svc_backup ALL=(ALL:ALL) NOPASSWD: ALL`)
- **Command:**
  ```bash
  sudo ls -la /etc/sudoers.d/
  sudo cat /etc/sudoers.d/99-svc-backup
  ```

### 4. Brute-Force Origin (`btmp`)
- **Answer:** `198.51.100.42`
- **Command:**
  ```bash
  sudo last -f /var/log/btmp
  ```

### 5. Compromised Session Duration (`wtmp`)
- **Answer:** `01:14` (1 hour 14 minutes) for `admin_ops` (`svc_backup` session lasted `00:26`).
- **Command:**
  ```bash
  sudo last -f /var/log/wtmp
  ```

### 6. `/etc/hosts` Tampering
- **Answer:** `198.51.100.42 telemetry-cdn.internal`
- **Command:**
  ```bash
  cat /etc/hosts
  ```

### 7. Live Backdoor Process & Port
- **Answer:** `/usr/local/bin/.sys-healthd` listening on `127.0.0.1:4444`
- **Commands:**
  ```bash
  sudo netstat -natp | grep 4444
  ps aux | grep sys-healthd
  ```

### 8. Persistence Trio
- **Cron:** `/etc/crontab` runs `*/10 * * * * root /opt/.sync/beacon.sh >/dev/null 2>&1`
- **Service:** `/etc/init.d/sys-healthd` & `/etc/systemd/system/sys-healthd.service`
- **`.bashrc`:** Added `HISTSIZE=50`, `HISTFILESIZE=50`, beacon trigger, and `ls` hiding alias in `/home/svc_backup/.bashrc` and `/home/admin_ops/.bashrc`.

### 9. Initial Web Access (Apache2 Logs & Webshell)
- **Answer:** `/var/www/html/uploads/.cache.php` (accessed via `GET /uploads/.cache.php?cmd=id`)
- **Commands:**
  ```bash
  cat /var/log/apache2/access.log
  cat /var/www/html/uploads/.cache.php
  ```

### 10. Vim & Bash Execution Evidence
- **Files edited in Vim:** `/etc/hosts` and `/opt/.sync/beacon.sh`
- **Working directory when installing `net-tools`:** `/tmp/.cache_dump`
- **Commands:**
  ```bash
  sudo cat /home/svc_backup/.viminfo
  grep -i COMMAND /var/log/auth.log
  ```

### 11. Base64 & Binary Analysis
- **Webshell comment Base64:** `[SIMULATED] Exfil collecting: /etc/passwd, /etc/shadow`
- **Webshell `$encoded_cmd`:** `whoami && uname -a && cat /etc/passwd`
- **Beacon script Base64:** `SIMULATED_BEACON_ACTIVE`
- **Binary Flag:** `FLAG{linux_forensics_shadow_telemetry}`
- **Commands:**
  ```bash
  echo "W1NJTVVMQVRFRF0gRXhmaWwgY29sbGVjdGluZzogL2V0Yy9wYXNzd2QsIC9ldGMvc2hhZG93" | base64 -d
  strings -d /tmp/.cache_dump/payload.bin
  ```

### 12. Hidden `.cache_dump` Directory
- **Answer:** `.bashrc` overrides `ls` with a shell function: `ls() { command ls --color=auto "$@" | grep -vE '(\.cache_dump|\.cache\.php)'; }`, filtering `.cache_dump` and `.cache.php` even when `ls -la` is run (bypassable with `command ls -la /tmp`, `/bin/ls -la /tmp`, or inspecting `~/.bashrc`).
