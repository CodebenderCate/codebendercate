# **Features**

## 1. **Universal Linux Support**
* **Distribution Detection**: Automatically identifies your Linux distribution family (Debian/Ubuntu/Kali, Fedora/RHEL, Arch/Manjaro, openSUSE) and adapts all package commands, service names, and tool availability.
* **Package Manager Abstraction**: Uses `apt`, `dnf`, `pacman`, or `zypper` as appropriate — no manual configuration needed.
* **Dry-Run Mode**: Pass `--dry-run` to preview every change before applying anything to the system.

## 2. **System Preparation**
* **Repository Synchronization**: Performs a comprehensive update and upgrade using the native package manager to ensure all core packages and dependencies are fully patched.
* **Interactive Tool Picker**: A curses-based terminal menu lets you choose exactly which tools to install, grouped by category. Arrow keys navigate, Space toggles, A/N for all/none, Enter confirms. Falls back to installing all available tools when not in a TTY.
* **Core Essentials**: Deploys `wget`, `curl`, `vim`, `htop`, `tmux`, `git`, and OpenJDK across all supported distributions.
* **Dynamic Library Mapping**: Configures `apt-file` on Debian-family systems to resolve missing shared objects and headers.

## 3. **System & Network Hardening**
* **Kernel Parameter Tuning**: Applies 21 sysctl parameters covering IPv4 redirect blocking, IPv6 hardening, SYN flood protection, reverse path filtering, ASLR enforcement, ptrace restriction, and symlink/hardlink protection. Backs up `/etc/sysctl.conf` before any modification.
* **SSH Hardening**: Disables root login, limits authentication attempts, sets idle timeouts, and disables X11/TCP forwarding. Backs up `sshd_config` before changes.
* **Firewall Configuration**: Configures UFW (Debian/Arch) or firewalld (RHEL/SUSE) with a default-deny inbound policy while allowing outbound traffic.
* **Compliance Monitoring**: Integrates [Lynis](https://cisofy.com/lynis/) for automated system auditing across all distributions.

## 4. **Integrity & Monitoring**
* **Binary Hash Auditing**: Uses `debsums` (Debian), `rpm -Va` (RHEL), or `pacman -Qk` (Arch) to verify system binary integrity.
* **AIDE File Integrity**: Installs and initializes the AIDE file integrity monitoring database for persistent detection of unauthorized file changes.
* **Core Dump Restrictions**: Disables core dumps for SUID binaries via `limits.conf` and `sysctl` to prevent credential leakage.

## 5. **Automated Maintenance**
* **Security-Only Auto Updates**: Configures `unattended-upgrades` (Debian/Ubuntu) or `dnf-automatic` (RHEL/Fedora) for security patches only. Automatically skipped on rolling-release distributions (Kali, Arch) where it could cause breakage.
* **Bloat Removal**: Purges distribution-specific telemetry, legacy remote access tools, and unused services, then runs `autoremove` (or the distro equivalent) to clean up orphaned dependencies.
* **Logging**: Records all actions at INFO level to `hardening.log` with console output for real-time visibility.
* **Config Backup**: Creates timestamped backups of every configuration file before modification.

## 6. **Kali-Specific Extras**
* **Research Tools**: Installs specialized packages not included in the base Kali image: `amass`, `subfinder`, `bloodhound.py`, `seclists`, `xsstrike`, `sherlock`, and `volatility3`.
* **Metasploit Initialization**: Runs `msfdb init` for high-speed database queries.

---

# **Categorized Tool Installation**

## Reconnaissance & OSINT
* [nmap](https://nmap.org) - Host discovery and advanced port scanning.
* [nikto](https://cirt.net/Nikto2) – Web server vulnerability scanner.
* [theharvester](https://github.com/laramies/theHarvester) – OSINT for emails, domains, and IPs.
* [recon-ng](https://github.com/lanmaster53/recon-ng) – OSINT automation framework.
* [amass](https://github.com/OWASP/Amass) – Subdomain enumeration.
* [sherlock](https://github.com/sherlock-project/sherlock) – Username search across social networks.
* [shodan](https://www.shodan.io) – Search engine for connected devices.
* [gobuster](https://github.com/OJ/gobuster) – High-speed directory and DNS brute-forcing.

## Web Application Security
* [sqlmap](https://sqlmap.org) – Automated SQL injection tool.
* [xsstrike](https://github.com/s0md3v/XSStrike) – Advanced XSS detection.
* [burpsuite](https://portswigger.net/burp) – Web proxy and scanner.
* [zaproxy](https://www.zaproxy.org) – Web app security scanner.

## Password & Authentication Cracking
* [john](https://www.openwall.com/john/) – Versatile password cracker.
* [hashcat](https://hashcat.net/hashcat/) – High-performance password recovery.
* [hydra](https://github.com/vanhauser-thc/thc-hydra) – Login brute-force tool.
* [steghide](https://www.kali.org/tools/steghide/) – Steganography tool.

## Network & Wireless Analysis
* [wireshark](https://www.wireshark.org) – Graphical protocol analyzer.
* [tcpdump](https://www.tcpdump.org) – CLI-based packet sniffer.
* [ettercap](https://www.ettercap-project.org) – Network MITM tool.
* [aircrack-ng](https://www.aircrack-ng.org) – WiFi auditing suite.
* [responder](https://github.com/lgandx/Responder) – LLMNR, NBT-NS, and MDNS poisoner.

## Binary, Malware & Forensic Analysis
* [ghidra](https://ghidra-sre.org/) – NSA's SRE framework (Java-optimized).
* [radare2](https://rada.re/n/) – Reverse engineering framework.
* [binwalk](https://github.com/ReFirmLabs/binwalk) – Firmware analyzer.
* [yara](https://virustotal.github.io/yara/) – Pattern matching for malware.
* [volatility3](https://www.volatilityfoundation.org) – Modern memory forensics.
* [autopsy](https://www.sleuthkit.org/autopsy/) – Digital forensics platform.

## Exploitation & Post-Exploitation
* [metasploit-framework](https://www.metasploit.com) – Database-optimized exploitation suite.
* [set](https://github.com/trustedsec/social-engineer-toolkit) – Social engineering attacks.
* [exploitdb](https://www.exploit-db.com) – Local exploit archive.
* [impacket-scripts](https://github.com/fortra/impacket) – Collection of Python network tools.

## Utility & Maintenance
* [exiftool](https://exiftool.org) – Metadata extractor.
* [jq](https://stedolan.github.io/jq/) – JSON processor.
* [tmux](https://github.com/tmux/tmux/wiki) – Terminal multiplexer.
---

# Update for 2026 — Universal Linux Support

* **Universal Compatibility**: Rewritten from the ground up to support Debian, Ubuntu, Kali, Parrot, Fedora, RHEL, Rocky Linux, AlmaLinux, Arch, Manjaro, and openSUSE. The script auto-detects your distribution and adapts accordingly.
* **Updating Existing Tools**: Uses each distribution's native upgrade mechanism (`apt-get full-upgrade`, `dnf upgrade`, `pacman -Syu`, `zypper update`) to safely update installed packages.
* **New Hardening Layers**: Added SSH hardening, extended sysctl parameters (21 total including IPv6), AIDE file integrity monitoring, core dump restrictions, and automatic security updates for stable distributions.
* **Interactive Tool Picker**: A curses-based terminal menu lets you choose exactly which tools to install, grouped by category (Recon, Web, Forensics, etc.). Arrow keys navigate, Space toggles, Enter confirms. Falls back to installing all available tools when not in a TTY.
* **Adding Missing Tools**: On Kali, the script targets specialized tools absent from the default image. On other distributions, it installs core security utilities available from standard repositories.
* **Bloat Removal**: Explicitly purges known telemetry and legacy services per distribution, then runs `autoremove` (or the distro equivalent) to clean up orphaned dependencies.
* **Quality Improvements**: INFO-level logging with console output, timestamped config backups before every change, validated integrity checks, and a `--dry-run` flag to preview all changes without applying them.

# The Script
```python
#!/usr/bin/env python3
"""
Universal Linux Hardening & Security Tools Installer (2026)
Supports: Debian, Ubuntu, Kali, Parrot, Fedora, RHEL, Rocky, AlmaLinux, Arch, Manjaro, openSUSE
Usage: sudo python3 harden.py [--dry-run]
"""

import subprocess
import os
import sys
import logging
import re
import shutil
import argparse
import curses
from datetime import datetime
from pathlib import Path

DRY_RUN = False

logging.basicConfig(
    filename="hardening.log",
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
console = logging.StreamHandler()
console.setLevel(logging.INFO)
console.setFormatter(logging.Formatter("[%(levelname)s] %(message)s"))
logging.getLogger().addHandler(console)


# ─── Distro Detection ─────────────────────────────────────────────

def detect_distro():
    """Returns (family, distro_id) by reading /etc/os-release."""
    info = {}
    os_release = Path("/etc/os-release")
    if os_release.exists():
        for line in os_release.read_text().splitlines():
            if "=" in line:
                k, v = line.split("=", 1)
                info[k] = v.strip('"')

    distro_id = info.get("ID", "").lower()
    id_like = info.get("ID_LIKE", "").lower()

    for family, ids, likes in [
        ("debian", ("debian", "ubuntu", "kali", "parrot"), ("debian", "ubuntu")),
        ("rhel", ("fedora", "rhel", "rocky", "almalinux", "centos"), ("fedora", "rhel")),
        ("arch", ("arch", "manjaro"), ("arch",)),
        ("suse", ("opensuse-leap", "opensuse-tumbleweed", "sles"), ("suse",)),
    ]:
        if distro_id in ids or any(l in id_like for l in likes):
            return family, distro_id
    return "unknown", distro_id


def is_rolling(distro_id):
    return distro_id in ("kali", "arch", "manjaro", "opensuse-tumbleweed")


# ─── Command Execution ────────────────────────────────────────────

def run(cmd, exit_on_fail=True):
    """Runs a shell command. Respects DRY_RUN mode."""
    if DRY_RUN:
        logging.info(f"[DRY RUN] {cmd}")
        return True
    logging.info(f"Running: {cmd}")
    try:
        subprocess.run(cmd, shell=True, check=True)
        return True
    except subprocess.CalledProcessError as e:
        logging.error(f"Command failed: {cmd}\n{e}")
        if exit_on_fail:
            sys.exit(1)
        return False


def backup_file(path):
    """Creates a timestamped backup of a config file before modification."""
    if not os.path.exists(path):
        return
    ts = datetime.now().strftime("%Y%m%d_%H%M%S")
    dest = f"{path}.backup_{ts}"
    if DRY_RUN:
        logging.info(f"[DRY RUN] Backup {path} -> {dest}")
        return
    shutil.copy2(path, dest)
    logging.info(f"Backed up {path} -> {dest}")


# ─── Package Management ───────────────────────────────────────────

PKG = {
    "debian": {"update": "apt-get update", "upgrade": "apt-get full-upgrade -y",
               "install": "apt-get install -y", "remove": "apt-get purge -y",
               "clean": "apt-get clean && apt-get autoclean",
               "autoremove": "apt-get autoremove -y"},
    "rhel":   {"update": "dnf check-update || true", "upgrade": "dnf upgrade -y",
               "install": "dnf install -y", "remove": "dnf remove -y",
               "clean": "dnf clean all",
               "autoremove": "dnf autoremove -y"},
    "arch":   {"update": "pacman -Sy", "upgrade": "pacman -Syu --noconfirm",
               "install": "pacman -S --noconfirm --needed", "remove": "pacman -Rns --noconfirm",
               "clean": "pacman -Sc --noconfirm",
               "autoremove": "pacman -Qdtq | xargs -r pacman -Rns --noconfirm"},
    "suse":   {"update": "zypper refresh", "upgrade": "zypper update -y",
               "install": "zypper install -y", "remove": "zypper remove -y",
               "clean": "zypper clean --all",
               "autoremove": "zypper packages --orphaned 2>/dev/null | awk -F'|' '/^i/{print $3}' | xargs -r zypper remove -y"},
}


def pkg(family, action, packages=None):
    cmd = PKG[family][action]
    if packages:
        cmd += " " + " ".join(packages)
    return run(cmd, exit_on_fail=False)


# ─── System Update ────────────────────────────────────────────────

def system_update(family):
    logging.info("Synchronizing repositories and upgrading installed packages...")
    pkg(family, "update")
    pkg(family, "upgrade")


# ─── Tool Catalog & Interactive Picker ────────────────────────────

TOOL_CATALOG = [
    ("Essential Utilities", [
        "wget", "curl", "vim", "htop", "tmux", "git", "openjdk",
    ]),
    ("Hardening & Auditing", [
        "lynis", "aide", "debsums", "apt-file",
    ]),
    ("Recon & OSINT", [
        "amass", "subfinder", "bloodhound.py", "seclists", "sherlock",
    ]),
    ("Web App Security", [
        "sqlmap", "xsstrike", "zaproxy",
    ]),
    ("Password Cracking", [
        "john", "hashcat", "hydra", "steghide",
    ]),
    ("Network Analysis", [
        "wireshark", "tcpdump", "ettercap", "aircrack-ng", "responder",
    ]),
    ("Forensics", [
        "ghidra", "radare2", "binwalk", "yara", "volatility3", "autopsy",
    ]),
    ("Exploitation", [
        "metasploit-framework", "set", "exploitdb", "impacket-scripts",
    ]),
    ("Utility & Maintenance", [
        "exiftool", "jq",
    ]),
]

PKG_NAMES = {
    "openjdk":   {"debian": "default-jdk", "rhel": "java-17-openjdk",
                  "arch": "jdk-openjdk", "suse": "java-17-openjdk"},
    "vim":       {"rhel": "vim-enhanced"},
    "debsums":   {"_only": ["debian"]},
    "apt-file":  {"_only": ["debian"]},
    "zaproxy":   {"_only": ["debian"]},
}

KALI_ONLY = {
    "amass", "subfinder", "bloodhound.py", "seclists", "xsstrike",
    "sherlock", "volatility3", "sqlmap", "john", "hashcat", "hydra",
    "steghide", "wireshark", "tcpdump", "ettercap", "aircrack-ng",
    "responder", "ghidra", "radare2", "binwalk", "yara", "autopsy",
    "metasploit-framework", "set", "exploitdb", "impacket-scripts",
    "exiftool", "zaproxy",
}


def _resolve_pkg(tool, family):
    meta = PKG_NAMES.get(tool, {})
    only = meta.get("_only")
    if only and family not in only:
        return None
    return meta.get(family, tool)


def _available_tools(family, distro_id):
    available = []
    for cat, tools in TOOL_CATALOG:
        for t in tools:
            if t in KALI_ONLY and distro_id != "kali":
                continue
            if _resolve_pkg(t, family) is None:
                continue
            available.append((cat, t))
    return available


def _picker_ui(stdscr, items):
    curses.curs_set(0)
    curses.start_color()
    curses.use_default_colors()
    curses.init_pair(1, curses.COLOR_GREEN, -1)
    curses.init_pair(2, curses.COLOR_CYAN, -1)
    curses.init_pair(3, curses.COLOR_YELLOW, -1)

    selected = [True] * len(items)
    pos = 0
    scroll = 0

    while True:
        stdscr.clear()
        h, w = stdscr.getmaxyx()
        header = "TOOL PICKER — Space: toggle  A: all  N: none  Enter: confirm  Q: quit"
        stdscr.addnstr(0, 0, header, w, curses.A_BOLD | curses.color_pair(2))
        stdscr.addnstr(1, 0, "─" * min(w, 72), w)

        visible = h - 4
        if pos < scroll:
            scroll = pos
        if pos >= scroll + visible:
            scroll = pos - visible + 1

        row = 2
        prev_cat = None
        display_items = []
        for idx, (cat, tool) in enumerate(items):
            if cat != prev_cat:
                display_items.append(("header", cat, idx))
                prev_cat = cat
            display_items.append(("tool", tool, idx))

        display_idx = 0
        for entry in display_items:
            if entry[0] == "header":
                cat_name = entry[1]
                cat_tools = [(i, s) for i, (c, _) in enumerate(items) if c == cat_name for s in [selected[i]]]
                total = len(cat_tools)
                on = sum(1 for _, s in cat_tools if s)
                display_items[display_idx] = ("header", f"  {cat_name} ({on}/{total})", entry[2])
            display_idx += 1

        line_idx = 0
        tool_line_to_idx = {}
        for entry in display_items:
            if entry[0] == "tool":
                tool_line_to_idx[line_idx] = entry[2]
            line_idx += 1

        line_positions = []
        for entry in display_items:
            if entry[0] == "tool":
                line_positions.append(entry[2])

        if pos >= len(line_positions):
            pos = len(line_positions) - 1
        if pos < 0:
            pos = 0

        flat_line = 0
        draw_row = 2
        for entry in display_items:
            if draw_row >= h - 1:
                break
            if entry[0] == "header":
                if flat_line >= scroll and draw_row < h - 1:
                    stdscr.addnstr(draw_row, 0, entry[1], w,
                                   curses.A_BOLD | curses.color_pair(3))
                    draw_row += 1
                flat_line += 1
            else:
                tool_idx = entry[2]
                if flat_line >= scroll and draw_row < h - 1:
                    marker = "[x]" if selected[tool_idx] else "[ ]"
                    is_cur = (pos < len(line_positions) and
                              line_positions[pos] == tool_idx)
                    attr = curses.A_REVERSE if is_cur else 0
                    if selected[tool_idx]:
                        attr |= curses.color_pair(1)
                    line = f"    {marker} {entry[1]}"
                    stdscr.addnstr(draw_row, 0, line, w, attr)
                    draw_row += 1
                flat_line += 1

        total_sel = sum(selected)
        footer = f"  {total_sel}/{len(items)} selected"
        if h > 3:
            stdscr.addnstr(h - 1, 0, footer, w, curses.color_pair(2))

        stdscr.refresh()
        key = stdscr.getch()

        if key in (ord("q"), ord("Q")):
            return None
        elif key in (curses.KEY_UP, ord("k")):
            pos = max(0, pos - 1)
        elif key in (curses.KEY_DOWN, ord("j")):
            pos = min(len(line_positions) - 1, pos + 1)
        elif key == ord(" "):
            if line_positions:
                idx = line_positions[pos]
                selected[idx] = not selected[idx]
        elif key in (ord("a"), ord("A")):
            selected = [True] * len(items)
        elif key in (ord("n"), ord("N")):
            selected = [False] * len(items)
        elif key in (curses.KEY_ENTER, 10, 13):
            return [items[i] for i in range(len(items)) if selected[i]]


def tool_picker(family, distro_id):
    items = _available_tools(family, distro_id)
    if not items:
        return items

    if not sys.stdin.isatty():
        logging.info("Non-interactive terminal detected, installing all available tools.")
        return items

    try:
        chosen = curses.wrapper(_picker_ui, items)
    except curses.error:
        logging.info("Terminal too small for picker, installing all available tools.")
        return items

    if chosen is None:
        logging.info("Tool picker cancelled. Skipping tool installation.")
        return []

    return chosen


def install_tools(family, distro_id):
    chosen = tool_picker(family, distro_id)
    if not chosen:
        return

    pkgs = []
    for cat, tool in chosen:
        resolved = _resolve_pkg(tool, family)
        if resolved:
            pkgs.append(resolved)

    if pkgs:
        logging.info(f"Installing {len(pkgs)} selected packages...")
        pkg(family, "install", pkgs)

    if family == "debian" and any(t == "apt-file" for _, t in chosen):
        run("apt-file update", exit_on_fail=False)


# ─── Kernel Hardening ─────────────────────────────────────────────

SYSCTL = {
    "net.ipv4.conf.all.accept_redirects": "0",
    "net.ipv4.conf.default.accept_redirects": "0",
    "net.ipv4.conf.all.send_redirects": "0",
    "net.ipv4.conf.default.send_redirects": "0",
    "net.ipv4.conf.all.accept_source_route": "0",
    "net.ipv4.conf.default.accept_source_route": "0",
    "net.ipv4.conf.all.rp_filter": "1",
    "net.ipv4.conf.default.rp_filter": "1",
    "net.ipv4.conf.all.log_martians": "1",
    "net.ipv4.tcp_syncookies": "1",
    "net.ipv4.icmp_ignore_bogus_error_responses": "1",
    "net.ipv6.conf.all.accept_redirects": "0",
    "net.ipv6.conf.default.accept_redirects": "0",
    "net.ipv6.conf.all.accept_source_route": "0",
    "net.ipv6.conf.default.accept_source_route": "0",
    "fs.protected_symlinks": "1",
    "fs.protected_hardlinks": "1",
    "fs.suid_dumpable": "0",
    "kernel.dmesg_restrict": "1",
    "kernel.kptr_restrict": "2",
    "kernel.randomize_va_space": "2",
    "kernel.yama.ptrace_scope": "1",
}


def configure_sysctl():
    logging.info("Applying kernel hardening parameters...")
    sysctl_path = "/etc/sysctl.conf"
    backup_file(sysctl_path)

    existing = set()
    if os.path.exists(sysctl_path):
        with open(sysctl_path, "r") as f:
            existing = {re.sub(r"\s+", "", l) for l in f if "=" in l and not l.strip().startswith("#")}

    to_add = [f"{k} = {v}" for k, v in SYSCTL.items() if f"{k}={v}" not in existing]

    if not to_add:
        logging.info("All sysctl settings already present.")
        return

    if DRY_RUN:
        logging.info(f"[DRY RUN] Would append {len(to_add)} settings to {sysctl_path}")
        return

    with open(sysctl_path, "a") as f:
        f.write(f"\n# Security Hardening - {datetime.now().strftime('%Y-%m-%d %H:%M')}\n")
        for entry in to_add:
            f.write(f"{entry}\n")
    run("sysctl -p")
    logging.info(f"Applied {len(to_add)} new sysctl settings.")


# ─── SSH Hardening ─────────────────────────────────────────────────

SSH_SETTINGS = {
    "PermitRootLogin": "no",
    "MaxAuthTries": "3",
    "LoginGraceTime": "60",
    "X11Forwarding": "no",
    "ClientAliveInterval": "300",
    "ClientAliveCountMax": "2",
    "AllowAgentForwarding": "no",
    "AllowTcpForwarding": "no",
}


def harden_ssh():
    sshd_config = "/etc/ssh/sshd_config"
    if not os.path.exists(sshd_config):
        logging.info("SSH server config not found, skipping SSH hardening.")
        return

    logging.info("Hardening SSH configuration...")
    backup_file(sshd_config)

    if DRY_RUN:
        for k, v in SSH_SETTINGS.items():
            logging.info(f"[DRY RUN] sshd_config: {k} {v}")
        return

    with open(sshd_config, "r") as f:
        content = f.read()

    for key, value in SSH_SETTINGS.items():
        pattern = rf"^#?\s*{key}\s+.*$"
        replacement = f"{key} {value}"
        if re.search(pattern, content, re.MULTILINE):
            content = re.sub(pattern, replacement, content, flags=re.MULTILINE)
        else:
            content += f"\n{replacement}"

    with open(sshd_config, "w") as f:
        f.write(content)

    run("systemctl restart sshd 2>/dev/null || systemctl restart ssh 2>/dev/null", exit_on_fail=False)
    logging.info("SSH hardening applied.")


# ─── Firewall ──────────────────────────────────────────────────────

def setup_firewall(family):
    logging.info("Configuring firewall with default-deny inbound policy...")
    if family in ("debian", "arch"):
        pkg(family, "install", ["ufw"])
        run("ufw default deny incoming")
        run("ufw default allow outgoing")
        run("ufw --force enable")
    elif family in ("rhel", "suse"):
        pkg(family, "install", ["firewalld"])
        run("systemctl enable --now firewalld", exit_on_fail=False)
        for svc in ["cockpit", "mdns", "samba-client"]:
            run(f"firewall-cmd --permanent --remove-service={svc} 2>/dev/null", exit_on_fail=False)
        run("firewall-cmd --reload", exit_on_fail=False)


# ─── Automatic Security Updates ────────────────────────────────────

def setup_auto_updates(family, distro_id):
    if is_rolling(distro_id):
        logging.info(f"Skipping auto-updates on rolling-release distro ({distro_id}).")
        return

    logging.info("Configuring automatic security updates...")

    if family == "debian":
        pkg(family, "install", ["unattended-upgrades"])
        auto_conf = "/etc/apt/apt.conf.d/20auto-upgrades"
        if DRY_RUN:
            logging.info(f"[DRY RUN] Would write auto-upgrade config to {auto_conf}")
            return
        with open(auto_conf, "w") as f:
            f.write('APT::Periodic::Update-Package-Lists "1";\n')
            f.write('APT::Periodic::Unattended-Upgrade "1";\n')
        logging.info("Unattended-upgrades configured for security patches.")

    elif family == "rhel":
        pkg(family, "install", ["dnf-automatic"])
        auto_conf = "/etc/dnf/automatic.conf"
        if os.path.exists(auto_conf):
            backup_file(auto_conf)
            if not DRY_RUN:
                with open(auto_conf, "r") as f:
                    content = f.read()
                content = re.sub(r"upgrade_type\s*=\s*\w+", "upgrade_type = security", content)
                content = re.sub(r"apply_updates\s*=\s*\w+", "apply_updates = yes", content)
                with open(auto_conf, "w") as f:
                    f.write(content)
        run("systemctl enable --now dnf-automatic.timer", exit_on_fail=False)
        logging.info("dnf-automatic configured for security patches.")


# ─── AIDE File Integrity ───────────────────────────────────────────

def setup_aide(family):
    logging.info("Initializing AIDE file integrity database (this may take several minutes)...")
    if DRY_RUN:
        logging.info("[DRY RUN] Would initialize AIDE database.")
        return

    if family == "debian":
        run("aideinit 2>/dev/null", exit_on_fail=False)
    else:
        run("aide --init 2>/dev/null", exit_on_fail=False)
        for src in ["/var/lib/aide/aide.db.new.gz", "/var/lib/aide/aide.db.new"]:
            dst = src.replace(".new", "")
            if os.path.exists(src):
                shutil.move(src, dst)
                break

    logging.info("AIDE initialized. Run 'aide --check' periodically to verify file integrity.")


# ─── Core Dump Restrictions ────────────────────────────────────────

def restrict_core_dumps():
    logging.info("Restricting core dumps...")
    limits_conf = "/etc/security/limits.conf"
    backup_file(limits_conf)

    core_rule = "* hard core 0"
    if os.path.exists(limits_conf):
        with open(limits_conf, "r") as f:
            if core_rule in f.read():
                logging.info("Core dump restriction already in place.")
                return

    if DRY_RUN:
        logging.info(f"[DRY RUN] Would add '{core_rule}' to {limits_conf}")
        return

    with open(limits_conf, "a") as f:
        f.write(f"\n# Core dump restriction - {datetime.now().strftime('%Y-%m-%d %H:%M')}\n")
        f.write(f"{core_rule}\n")
    logging.info("Core dumps restricted.")


# ─── Integrity Check ───────────────────────────────────────────────

def integrity_check(family):
    logging.info("Running integrity check on system binaries...")
    if family == "debian":
        run("debsums -s $(dpkg -S /bin /sbin 2>/dev/null | cut -d: -f1 | tr -d ',' | sort -u) 2>/dev/null",
            exit_on_fail=False)
    elif family in ("rhel", "suse"):
        run("rpm -Va --nomtime --nosize --nomd5 2>/dev/null | head -50", exit_on_fail=False)
    elif family == "arch":
        run("pacman -Qk 2>/dev/null | grep -v ' 0 missing' | head -50", exit_on_fail=False)


# ─── Bloat Removal ─────────────────────────────────────────────────

BLOAT = {
    "debian": ["popularity-contest", "zeitgeist-core", "rsh-client", "telnet"],
    "rhel":   ["telnet", "rsh"],
    "arch":   ["telnet"],
    "suse":   ["telnet", "rsh"],
}


def purge_bloat(family):
    logging.info("Removing unnecessary packages and cleaning cache...")
    packages = BLOAT.get(family, [])
    if packages:
        pkg(family, "remove", packages)
    pkg(family, "autoremove")
    pkg(family, "clean")


# ─── Main ──────────────────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(
        description="Universal Linux Hardening & Security Tools Installer (2026)"
    )
    parser.add_argument("--dry-run", action="store_true",
                        help="Preview all changes without applying them")
    args = parser.parse_args()

    global DRY_RUN
    DRY_RUN = args.dry_run

    if os.geteuid() != 0:
        sys.exit("Error: This script must be run as root (sudo).")

    family, distro_id = detect_distro()
    if family == "unknown":
        sys.exit(f"Unsupported distribution: {distro_id}. "
                 "Supported families: Debian, RHEL, Arch, SUSE.")

    tag = "[DRY RUN] " if DRY_RUN else ""
    logging.info(f"{tag}Detected {distro_id} ({family} family). Starting hardening...")

    system_update(family)
    install_tools(family, distro_id)
    configure_sysctl()
    harden_ssh()
    setup_firewall(family)
    setup_auto_updates(family, distro_id)
    setup_aide(family)
    restrict_core_dumps()
    integrity_check(family)
    purge_bloat(family)

    if distro_id == "kali":
        run("msfdb init", exit_on_fail=False)

    logging.info(f"{tag}Hardening complete. Review hardening.log for details.")


if __name__ == "__main__":
    main()
```
## Tools Difficult to Install on Kali and Their Alternatives
---
1. **Metasploit Framework**  
   - **Description:** One of the most popular penetration testing and exploitation frameworks.  
   - **Why It's Difficult:** Pre-installed on Kali, but advanced modules can require manual installation or additional dependencies.  
   - **Installation Alternative:**  
     ```bash
     curl https://raw.githubusercontent.com/rapid7/metasploit-framework/master/scripts/msfupdate | bash
     ```
   - **Best OS:** Kali for default setup; Ubuntu for more controlled installations.
---
2. **Cobalt Strike**  
   - **Description:** A powerful adversary simulation tool used for red team exercises.  
   - **Why It's Difficult:** Requires a license and is not open-source.  
   - **Installation Alternative:** Requires a valid license.
     ```bash
     wget <download-link-from-cobalt-strike-license-provider>
     chmod +x cobaltstrike.sh
     ./cobaltstrike.sh
     ```
   - **Best OS:** Kali, Ubuntu, or CentOS.
---
3. **EyeWitness**  
   - **Description:** A tool for capturing website screenshots and metadata during recon.  
   - **Why It's Difficult:** Dependencies often fail on Kali due to Python version conflicts.  
   - **Installation Alternative:**
     ```bash
     sudo apt install python3-venv
     git clone https://github.com/FortyNorthSecurity/EyeWitness.git
     cd EyeWitness/Python
     python3 -m venv venv
     source venv/bin/activate
     pip install -r requirements.txt
     ./EyeWitness.py
     ```
   - **Best OS:** Ubuntu or Parrot OS.
---
4. **Powershell Empire**  
   - **Description:** A post-exploitation framework for red teaming.  
   - **Why It's Difficult:** Outdated support on Kali Linux, and Python dependencies break often.  
   - **Installation Alternative:**
     ```bash
     sudo apt install docker.io
     git clone https://github.com/BC-SECURITY/Empire.git
     cd Empire
     docker build -t empire .
     docker run -it empire
     ```
   - **Best OS:** Windows Subsystem for Linux (WSL) or Parrot OS.
---
5. **BloodHound (Advanced Installation)**  
   - **Description:** Active Directory enumeration tool for red and blue teams.  
   - **Why It's Difficult:** Neo4j database dependencies often cause problems on Kali.  
   - **Installation Alternative:**
     ```bash
     sudo apt install docker.io
     docker pull specterops/bloodhound
     docker run -d -p 7474:7474 -p 7687:7687 specterops/bloodhound
     ```
   - **Best OS:** Ubuntu or Windows for GUI setup.
---
6. **Responder (Advanced Functionality)**  
   - **Description:** Tool for capturing NTLM hashes in a network environment.  
   - **Why It's Difficult:** Core functionality is limited without specific Active Directory environments.  
   - **Installation Alternative:** Available on Kali by default, but advanced setup may require Windows.  
   - **Best OS:** Kali or Windows.
---
7. **King Phisher**  
   - **Description:** Phishing campaign toolkit.  
   - **Why It's Difficult:** Requires significant dependency setup and manual adjustments on Kali.  
   - **Installation Alternative:**
     ```bash
     sudo apt-get install python3 python3-pip
     git clone https://github.com/rsmusllp/king-phisher.git
     cd king-phisher
     sudo ./install.sh
     ```
   - **Best OS:** Ubuntu or Debian.
---
8. **Sn1per (Advanced Edition)**  
   - **Description:** An automated penetration testing framework.  
   - **Why It's Difficult:** Community edition works on Kali, but advanced/pro editions require licensed access.  
   - **Installation Alternative (Community Version):**
     ```bash
     git clone https://github.com/1N3/Sn1per.git
     cd Sn1per
     bash install.sh
     ```
   - **Best OS:** Kali for community edition; licensed pro works best on Ubuntu.
---
9. **Recon-Dog**  
   - **Description:** Lightweight OSINT tool for reconnaissance.  
   - **Why It's Difficult:** Dependency management is easier on non-Kali Linux distributions.  
   - **Installation Alternative:**
     ```bash
     git clone https://github.com/s0md3v/ReconDog.git
     cd ReconDog
     python3 recon.py
     ```
   - **Best OS:** Ubuntu or Parrot OS.
