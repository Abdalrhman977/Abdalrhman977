# Hi, I'm Abdalrhman Ahmed 👋

**Systems & Infrastructure Specialist** in Cairo, Egypt, with 3+ years of hands-on IT across multi-site companies: a restaurant group with 16 branches, HQ, a factory and a warehouse, and before that a financial trading firm.

I also build infrastructure in a home lab and document each step: what I built, how I tested it, what broke and how I fixed it.

- 💼 **Now:** IT Specialist for the restaurant group: branch networks, new branch setup (Windows, routers, access points, POS), and troubleshooting for POS/ERP, printers and IP cameras
- 🎯 **Open to:** Systems Administrator and Infrastructure roles, on-site, hybrid or remote
- 📚 **Next:** Azure (AZ-104)
- 📫 **Contact:** [LinkedIn](https://www.linkedin.com/in/abdalrhman-ahmed-a17a48238/)

---

## 🧪 Main project: [it-infra-labs](https://github.com/Abdalrhman977/it-infra-labs)

Home labs in VMware Workstation, with screenshots, tests and troubleshooting notes.

| Lab | What I built and tested | Status |
|---|---|---|
| [Active Directory](https://github.com/Abdalrhman977/it-infra-labs/tree/main/01-ad-lab) | Two domain controllers, DNS, DHCP failover, Group Policy, a file server with quotas, backup and restore. The client still logs in with DC01 switched off. | ✅ Done |
| [Linux](https://github.com/Abdalrhman977/it-infra-labs/tree/main/04-linux) | Ubuntu Server: SSH keys only, nginx, `ufw` firewall, team share, daily backup with cron and a tested restore. Broke nginx on purpose and traced it through the logs. | ✅ Done |
| [Wireshark](https://github.com/Abdalrhman977/it-infra-labs/tree/main/03-wireshark) | DHCP, DNS, TCP and TLS captures, HTTP vs HTTPS, a 15-filter cheat sheet | ✅ Home network done, AD traffic next |
| Networking | VLANs, routing, OSPF, ACLs | 🗓️ Planned |
| Azure | Entra ID, virtual networks, VMs | 🗓️ Planned |

## 🔧 Tools I built for real IT problems

| Project | Problem it solves |
|---|---|
| [Branch monitoring](https://github.com/Abdalrhman977/it-infra-labs/tree/main/06-branch-monitoring) | Nobody knew a branch was offline until someone called. Uptime Kuma now checks each branch over two paths, which helps show where the fault is. |
| [it-ticket-log](https://github.com/Abdalrhman977/it-ticket-log) | Support issues came in by phone and were never written down. A small Flask app logs them and shows repeat problems. |
| [ap-reboot-tools](https://github.com/Abdalrhman977/ap-reboot-tools) | Restarts access points and routers remotely, one or a whole list, with no site visit. |
| [ip-change](https://github.com/Abdalrhman977/ip-change) | Switches a Windows PC's Wi-Fi between DHCP and a static IP from a small menu, without opening the network settings each time. |
| [file-vault](https://github.com/Abdalrhman977/file-vault) | Learning project: encrypts files with a password (AES-256-GCM). |

I write scripts and apps with AI help, then read, test and deploy them myself.

---

## 🛠️ Skills

| Area | Tools |
|---|---|
| **Windows** | Windows Server, Active Directory, DNS, DHCP, Group Policy, file shares, NTFS permissions |
| **Linux** | Ubuntu Server, SSH, nginx, `ufw`, systemd, cron |
| **Networking** | TCP/IP, routers, access points, Wireshark |
| **Scripting** | PowerShell, Bash, Python |
| **Support** | POS/ERP systems, printers, IP camera/NVR troubleshooting, remote support, documentation |

## 📜 Training

Courses at IT Gate Academy (training courses, not vendor certifications):

- **Systems:** MCSA (Windows Server), Linux Admin 1 and 2
- **Networking:** CCNA
- **Security:** CEH, OSCP
