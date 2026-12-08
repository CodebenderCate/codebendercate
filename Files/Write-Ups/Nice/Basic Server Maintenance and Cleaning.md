# Basic Server Maintenance and Cleaning [NG]

- **Challenge author:** Steven Rodriguez
- **Framework category:** Operate and Maintain
- **Specialty area:** Systems Administration
- **Work role:** System Administrator
- **Task description:** Conduct periodic system maintenance including cleaning (both physically and electronically), disk checks, routine reboots, data dumps, and testing. (T0435)

## Scenario
> Several of our employees have been complaining about computers not functioning properly and in turn causing a negative effect on work productivity. I've come to the conclusion that DASwebs is in need of a regular maintenance plan. This plan needs to cover basic maintenance that will be ran often as well as more thorough maintenance that will be done less frequently. You will create a detailed guide as to what types of maintenance will be done and maintenance scheduling. If accepted, your guide will be what we have interns using to conduct said maintenance.

## Additional Information
This is a hybrid challenge, so there are no automated checks. The only deliverable is a report or plan, written in the documentation tab of the workspace, with a tagged list of the applications used at the bottom. More details and objectives come up in the challenge meeting, which starts once the challenge is deployed.

The workspace logins are the challenge defaults:
- **Virtual machines and services:** `playerone` / `password123`
- **Firewall web interface:** `admin` / `password123`

## Meeting Notes
<img src="Images/phpnVMu8p.png" alt="Challenge meeting chat. Coworkers say their computers are slow, server performance has degraded, the production web server's kernel hasn't been updated in a while, and the computers are dusty. Gary Thatcher asks playerone for a detailed cleaning and maintenance plan covering: a way to test whether the Prod-Web boot partition is full, since it keeps causing kernel update problems; how often to run disk checks and with what tools on the Prod-Web, Dev-Web, Mail, Domain-Controller, Fileshare and Backup servers; an automated, scheduled configuration datadump from the Firewall to the Backup server; and whether routine reboots of those servers are needed, and if so when and how often."/>

## Virtual Machines
<img src="Images/phpc39yAn.png" alt="Virtual machine list, all powered on: Backup, Database, Dev-Web, Domain-Controller, Fileshare, Firewall, Mail, Prod-Web, Security-Desk, Workstation-Desk."/>

## My Solution

### Tools Used
- **Built-in Windows tools:** Windows Update, Firewall, Device Manager, Backup and Restore, Local Security Policy, network adapter settings, Windows Security, access control, This PC, Network & Internet settings
- **Hardware:** BIOS update, compressed air, external storage device
- **Process:** cloud backups, dedicated teams, routines

### What I Found
Workstation-Desk is a 64-bit OS with 4.0 GB of RAM. Every security check shows "okay" except virus protection, which found one threat. There doesn't appear to be a network error.

- **Updates:** The machine is missing updates, but network policy doesn't let the workstation user update it themselves.
- **Security policy:** Many of the local security policies can be reached by end users, and the menu isn't locked to admin-only access. The policies that are there are outdated or don't fit the company's setting.
- **Drives:** The accessible drives are the onboard drives, a flash drive, and a network share. None of them look like they've been defragmented, compressed, or cleaned up.
- **Network share:** The share gives open access to a file called "employee performance reviews," which should be confidential.
- **Flash drive:** It shows used space, but with "show hidden files" turned on there are still no files visible. That's a security concern.

The reasonable assumption here is that nobody has been maintaining either the machines or the network.

### The Plan
- **Physical maintenance:** Clean the dust out of the machines, check for bad cables or hardware, and update or upgrade hardware as needed.
- **Software maintenance:** Keep the operating system, directory domain, users (remove outdated ones), passwords, admin privileges, access management and monitoring, and software and security updates current. Run disk checks and cleanups and the rest of the digital upkeep. A designated team should own this and monitor it, instead of a "when I remember" strategy.
- **Data maintenance:** Confidential information should be monitored regularly, checked for inactivity or breaches, backed up, and protected with access management and security controls.
- **What "regularly" means:** Build the schedule around what the machines and the data need, not what's convenient for the users or admins. Split the work between teams by area instead of handing random tasks to random people. For example, security audits should be a separate team from physical maintenance.
- **Audits and management:** There's already a virus on the system, so routine security scans make sense to find out whether a threat or risk exists and what to do about it. When a threat is found, follow up with threat analysis and incident response to figure out why it happened and how to keep it from happening again.
- **Reboots and restores:** Updates only help if the machines actually keep them. Regular reboots make sure updates get applied. If something is lost on reboot, restore from backup and track down what caused the loss.
