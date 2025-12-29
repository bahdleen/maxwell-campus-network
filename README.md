# Maxwell Campus Network — BGP-Enabled Campus + DMZ (EVE-NG / Cisco + ASAv)

This repository documents an enterprise-style campus network design for **Maxwell Campus Network**, a small elite community campus with capped growth targets for the next five years.  
The implementation demonstrates **dual-ISP edge routing using BGP**, VLAN segmentation, and a secured **DMZ** enforced by Cisco **ASAv** firewalls.

## Highlights
- Dual ISP upstream with **BGP (AS 65010)** and **default-only inbound policy**
- Campus user VLANs: **10 / 20 / 30 / 40** (`10.10.10.0/24` ... `10.10.40.0/24`)
- DMZ network: `172.16.50.0/24`
- Two firewall zones:
  - **ASAv-I (Campus Edge)**: transit control + deterministic identity NAT for campus-to-DMZ
  - **ASAv-DMZ**: DMZ ACL enforcement + DMZ-to-Internet PAT

## Repository Layout
- `report/` – LaTeX report (`main.tex`)
- `topology/` – topology diagrams (plain, labelled, fully labelled)
- `screenshots/` – validation evidence (BGP, routing, NAT, ACL, tests)
- `configs/` – configuration excerpts for core router and firewalls
- `evidence/` – test notes / commands

## Build the Report
From the project root:

```bash
cd report
pdflatex main.tex
pdflatex main.tex
