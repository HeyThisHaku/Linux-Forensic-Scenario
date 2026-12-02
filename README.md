# Linux Forensic Scenario: Operation Shadow Telemetry

An educational, **100% benign** Linux intrusion simulation designed for a **fresh Ubuntu VM** (20.04 / 22.04 / 24.04), aligned with the **TryHackMe Linux Forensics** curriculum (OS & Accounts, System Configuration, Persistence Mechanisms, Evidence of Execution, and Log Files).

> **Safety Notice:** All artifacts created by `setup_scenario.sh` are non-destructive simulations. No real malware, remote shell execution, or outbound C2 traffic occurs.

---

## Scenario Briefing (For Students / Investigators)

You have been called in to investigate a suspected breach on an internal Ubuntu web server (`corp-portal-02`). Yesterday afternoon, an external attacker probed the Apache web server, compromised an account, escalated privileges, planted persistence mechanisms, and staged mock company data before disconnecting.

Your mission is to analyze the live Ubuntu machine and reconstruct the full attack chain.

---

## Deployment (On a Fresh Ubuntu VM as Root)

### Option 1: One-Line Install via `curl` (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/HeyThisHaku/Linux-Forensic-Scenario/main/setup_scenario.sh | sudo bash
```

*(If `curl` is not installed yet, use `wget`)*:
```bash
wget -qO- https://raw.githubusercontent.com/HeyThisHaku/Linux-Forensic-Scenario/main/setup_scenario.sh | sudo bash
```

To re-verify all artifacts via `curl`:
```bash
curl -fsSL https://raw.githubusercontent.com/HeyThisHaku/Linux-Forensic-Scenario/main/setup_scenario.sh | sudo bash -s -- --verify
```

### Option 2: Clone Repository

```bash
git clone https://github.com/HeyThisHaku/Linux-Forensic-Scenario.git
cd Linux-Forensic-Scenario
chmod +x setup_scenario.sh
sudo ./setup_scenario.sh
```

---

## Investigation Challenges

1. **Previous Hostname:** What was the server's previous hostname before it was changed to `corp-portal-02`? *(Hint: check rotated syslogs)*
2. **Rogue Account:** A backdoor user account was created on the system. What is its username, UID, and which privileged groups does it belong to?
3. **Sudoers Persistence:** Which file inside `/etc/sudoers.d/` grants passwordless root access to the rogue user?
4. **Brute-Force Origin:** Check failed login attempts (`btmp`). What external IP address attempted to brute-force SSH?
5. **Session Duration:** How long did the compromised `admin_ops` SSH session last? *(Hint: `last -f /var/log/wtmp`)*
6. **Hosts Tampering:** What suspicious domain mapping did the attacker add to `/etc/hosts`?
7. **Live Backdoor Process:** Identify the suspicious daemon running in the background and the local port it is listening on (`ps aux`, `netstat -natp`).
8. **Persistence Trio:** List all three persistence mechanisms left behind (Cron job, Startup service, and `.bashrc` modification).
9. **Initial Web Access:** Inspect Apache2 logs. What hidden PHP file in `/var/www/html/uploads/` did the attacker upload and trigger?
10. **Vim & Bash Execution:** What files did `svc_backup` edit using `vim`, and what working directory were they in when installing `net-tools`?
11. **Base64 & Binary Analysis:** Decode the Base64 payload found in the webshell/scripts and extract the hidden flag from `/tmp/.cache_dump/payload.bin` using `strings`.
12. **Data Staging:** Why doesn't `.cache_dump` show up when `svc_backup` or `admin_ops` runs a plain `ls` command?
