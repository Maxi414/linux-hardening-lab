# Linux Hardening Lab — OS Bunker

System hardening of an Ubuntu Server using CIS-aligned controls, measured with Lynis.

![Final Lynis Hardening Index](screenshots/18-lynis-final.png)

## Summary

This project demonstrates a complete **system hardening** workflow on a clean Ubuntu Server 22.04 LTS, applying nine security controls across six areas and measuring the impact with the Lynis auditing tool.

The system's Lynis **Hardening Index improved from 61 to 67**, but the real value of the lab is in the controls applied and understood — not in maximizing the score (see the *Note on the Lynis index* section).

This lab is the defensive counterpart to my [Network Audit Lab](https://github.com/Maxi414/network-audit-lab): there I *discovered* vulnerabilities on an intentionally weak host; here I *close* them by hardening a clean system.

The hardening combines two complementary approaches:

- **Prevention** — reduce the ways an attacker can get in (SSH, firewall, patching, passwords, kernel).
- **Detection** — know if someone got in (auditd, rkhunter, AIDE).

## Technologies Used

- Ubuntu Server 22.04 LTS
- VirtualBox
- Lynis (security auditing)
- UFW (firewall)
- auditd (event auditing)
- rkhunter (rootkit detection)
- AIDE (file integrity)
- unattended-upgrades, libpam-pwquality

## Environment

- **Platform:** VirtualBox
- **OS:** Ubuntu Server 22.04.5 LTS (clean install, no GUI)
- **Resources:** 2 GB RAM, 2 vCPU, 25 GB disk
- **Network:** NAT
- A **snapshot** was taken before applying any control, to allow rollback if a change broke access (especially relevant for SSH and firewall changes).

## Skills Demonstrated

- System hardening using a measure -> harden -> re-measure methodology
- SSH service hardening and live verification
- Firewall configuration with a deny-by-default policy
- Service surface reduction with criteria
- Security event auditing and file integrity monitoring
- Interpreting tool output and detecting silent failures
- Technical documentation and honest reporting

## Methodology

1. **Baseline** -> `lynis audit system`
2. **SSH hardening** -> `/etc/ssh/sshd_config`
3. **Firewall** -> UFW deny-by-default
4. **Automatic updates** -> unattended-upgrades
5. **Password policy** -> pwquality
6. **Service reduction** -> systemctl
7. **Event auditing** -> auditd
8. **Antimalware** -> rkhunter
9. **Kernel hardening** -> sysctl
10. **File integrity** -> AIDE
11. **Final audit** -> `lynis audit system` and comparison

---

## Phase 0 · Baseline

Before applying any control, the initial security posture was measured with Lynis.

```bash
sudo lynis audit system
```

**Result: Hardening Index = 61** (255 tests). Note the Malware scanner showing `[X]` — addressed later.

![Lynis baseline 61](screenshots/01-lynis-baseline.png)

---

## Phase 1 · SSH Hardening

SSH is the remote entry point to the server and the first target of any attacker. A backup of the config was made before editing (`cp sshd_config sshd_config.bak`).

Changes applied in `/etc/ssh/sshd_config`:

| Parameter | Value | Reason |
|---|---|---|
| `PermitRootLogin` | `no` | `root` is the account every attacker tries first. Disabling root over SSH removes the most obvious target; access is done via a normal user + `sudo`. |
| `MaxAuthTries` | `3` | Limits failed authentication attempts per connection, slowing brute-force attacks. |
| `PermitEmptyPasswords` | `no` | Explicitly blocks accounts with empty passwords. |

![SSH config edited](screenshots/02-ssh-config.png)

After editing, the service was restarted (`sudo systemctl restart ssh`) and the **active** configuration was verified — editing a file does nothing until the service reloads it:

```bash
sudo sshd -T | grep permitrootlogin
sudo sshd -T | grep maxauthtries
sudo sshd -T | grep permitemptypasswords
```

![SSH verification](screenshots/03-ssh-verification.png)

---

## Phase 2 · Firewall (UFW)

The core principle here is **deny by default**: block all incoming traffic and allow only what is explicitly needed.

The firewall started **inactive** (Ubuntu default):

![UFW inactive](screenshots/04-ufw-inactive.png)

SSH was allowed **before** enabling the firewall, to avoid locking out remote access:

```bash
sudo ufw allow ssh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

Final state — firewall active, denying all incoming except SSH:

![UFW active verbose](screenshots/05-ufw-active.png)

**Connection to the previous lab:** in the Network Audit Lab, Nmap revealed dozens of open ports on Metasploitable 2. Here the system exposes a **single** port (SSH).

---

## Phase 3 · Automatic Updates

An unpatched system is the number one entry vector — attackers exploit known, public vulnerabilities (CVEs). `unattended-upgrades` ensures security patches install automatically.

![unattended-upgrades enable](screenshots/06-updates-enable.png)

Verification that automatic updates are active:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

![Auto-upgrades config](screenshots/07-updates-verify.png)

---

## Phase 4 · Password Policy

Weak passwords are a common attack vector (brute-force, dictionary). Using `libpam-pwquality`, the following rules were set in `/etc/security/pwquality.conf`:

| Parameter | Value | Meaning |
|---|---|---|
| `minlen` | `12` | Minimum 12 characters |
| `dcredit` | `-1` | At least 1 digit |
| `ucredit` | `-1` | At least 1 uppercase |
| `lcredit` | `-1` | At least 1 lowercase |
| `ocredit` | `-1` | At least 1 symbol |

Negative values mean "at least one character of this type is required". These rules apply to **new** passwords. This complements `MaxAuthTries`: fewer attempts allowed, and each attempt made harder.

![pwquality config](screenshots/08-password-policy.png)

---

## Phase 5 · Disabling Unnecessary Services

Every running service is a potential entry point. The approach was to **first inspect**, then disable only what was clearly unnecessary — nothing blindly.

Listening services and running units were reviewed:

```bash
sudo ss -tulpn
systemctl list-units --type=service --state=running
```

![Running services before](screenshots/09-services-before.png)

Three services were identified as unnecessary on a virtual server and disabled:

| Service | Why it was unnecessary |
|---|---|
| `ModemManager` | Manages 3G/4G modems — none on a VM |
| `multipathd` | Storage multipath (SAN) — not needed with a single disk |
| `packagekit` | Package management for graphical environments — server has no GUI |

```bash
sudo systemctl disable --now ModemManager.service
sudo systemctl disable --now multipathd.service
sudo systemctl disable --now packagekit.service
```

The count dropped from 21 to 18 running services. Core services (`systemd-*`, `ssh`, `cron`, `dbus`, `rsyslog`) and `snapd` (kept due to Ubuntu dependencies) were left untouched after evaluation.

![Running services after](screenshots/10-services-after.png)

> Note: disabling `multipathd` returned a warning that it can still be activated by `multipathd.socket` — some services have an associated socket that can reactivate them on demand.

---

## Phase 6 · Event Auditing (auditd)

This is the shift from **prevention** to **detection**. `auditd` keeps a record of system events: who accessed what, who ran what, who tried to modify sensitive files. It is the foundation of SOC work — if prevention fails, auditd provides the evidence to answer *what was touched?* and *how did they get in?*

Service installed and verified as running:

![auditd status](screenshots/11-auditd-status.png)

A summary report confirms it is already recording events:

```bash
sudo aureport
```

![aureport summary](screenshots/12-auditd-report.png)

A custom rule was added to monitor changes to the user accounts file:

```bash
sudo auditctl -w /etc/passwd -p wa -k cambios_usuarios
sudo auditctl -l
```

`-w` watches the file, `-p wa` triggers on writes and attribute changes, `-k` tags the rule for later searching.

![auditd custom rule](screenshots/13-auditd-rule.png)

---

## Phase 7 · Antimalware (rkhunter)

Lynis penalized the absence of a malware scanner. **rkhunter** (Rootkit Hunter) was installed, its signature database updated, and a full system check run:

```bash
sudo apt install rkhunter -y
sudo rkhunter --update
sudo rkhunter --check --skip-keypress
```

The scan checked 498 rootkits with **no warnings**. Notably, it also confirmed the earlier SSH hardening ("SSH root access: Not allowed", "SSH protocol v1: Not set").

![rkhunter check](screenshots/14-rkhunter-check.png)

---

## Phase 8 · Kernel Hardening (sysctl)

Network and memory kernel parameters were hardened in `/etc/sysctl.conf` (collectively protecting against IP spoofing, malicious redirects, SYN flood, and enabling ASLR):

```
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
kernel.randomize_va_space = 2
```

![sysctl config](screenshots/15-sysctl-config.png)

Applied with `sudo sysctl -p`:

![sysctl applied](screenshots/16-sysctl-applied.png)

> **Learning note:** when verifying the output of `sysctl -p`, I detected that the `icmp_echo_ignore_broadcasts` parameter did **not** apply, due to a syntax error (I wrote `:` instead of `_`). The other six parameters applied correctly, as shown above. This reinforces a key lesson: a single typo can cause a security control to fail silently, so **verifying the output of each command is as important as running it**. The remaining six controls are active; this one is documented as pending correction.

---

## Phase 9 · File Integrity (AIDE)

AIDE complements auditd: while auditd records *events*, AIDE detects *changes to files*. It takes a hash "snapshot" of system files and compares against it to detect modifications — if an attacker alters a system binary, AIDE flags it.

```bash
sudo apt install aide -y
sudo aideinit
sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
sudo aide.wrapper --check
```

(On Ubuntu the correct command is `aide.wrapper --check`, not `aide --check`.)

![AIDE database](screenshots/17-aide-check.png)

---

## Results — Before / After

| Metric | Before | After |
|---|---|---|
| Lynis Hardening Index | 61 | 67 |
| Tests performed | 255 | 263 |
| Malware scanner | `[X]` | `[V]` |
| Running services | 21 | 18 |
| Exposed ports | (default) | 1 (SSH only) |

![Lynis final 67](screenshots/18-lynis-final.png)

### Note on the Lynis index

The index rose from 61 to 67 — a real but moderate improvement. This is worth understanding: the Lynis Hardening Index weighs hundreds of controls, many of them advanced or even counterproductive for a real system. Reaching 80+ requires industrial-grade hardening beyond the scope of an introductory lab. Some applied controls (password policy, audit rules) are only scored by Lynis under specific conditions, and there are penalties for areas not addressed here.

**The focus of this lab was applying and understanding fundamental hardening controls, prioritizing comprehension over maximizing the score.** Understanding why the index does not capture all the work is, itself, part of the learning.

---

## Conclusion

Starting from a clean Ubuntu Server, nine security controls were applied across six areas, combining prevention and detection. The system's attack surface was meaningfully reduced: root SSH access disabled, all incoming traffic denied except SSH, automatic patching enabled, strong password requirements enforced, unnecessary services removed, and event auditing, rootkit detection and file integrity monitoring put in place.

The lab connects directly to the Network Audit Lab: vulnerabilities discovered there (open services, weak access, outdated software) are the same categories of risk remediated here — closing the loop between offensive discovery and defensive response.

## Lessons Learned

- Editing a configuration file is not the same as applying it — every change was verified against the live service (`sshd -T`, `ufw status`, etc.).
- A single syntax typo can make a security control fail silently; always verify command output.
- The order of operations matters: SSH had to be allowed *before* enabling the firewall to avoid lockout.
- Reducing the service surface requires judgment — inspect first, disable only what is clearly unnecessary, and document what was kept and why.
- Security metrics like the Lynis index are useful but should not be treated as the sole measure of a system's hardening.

---

*Disclaimer: This lab was conducted in a fully isolated, controlled virtual environment for educational purposes only.*