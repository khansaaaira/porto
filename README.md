# Khansa Humaira — TJKT / Network Engineering Portfolio

A simple, responsive portfolio website for showcasing a networking lab project. The site is built with plain HTML and CSS so it can be hosted with GitHub Pages without a framework or build step.

## Featured project

**Small Office Network Infrastructure**  
Design and lab simulation of a small-office network using:

- VLAN segmentation (Admin, Operations, Guest, Server, Management)
- 802.1Q trunking
- Inter-VLAN routing (Router-on-a-Stick)
- DHCP and DNS
- Static default route and NAT overload
- Extended ACL for Guest network isolation
- Connectivity testing and troubleshooting documentation

> **Important:** This repository starts as a portfolio template and project design. Do not describe configurations as completed or tests as passed until you have implemented them and captured real evidence. Update the project status and evidence links accordingly.

## Preview locally

Open `index.html` in a browser. The topology image is stored at `assets/network-topology.svg`.

## Publish with GitHub Pages

1. Create a new public GitHub repository, for example `tjkt-network-portfolio`.
2. Upload all files and folders from this package to the repository root. Keep `index.html` at the root.
3. Open the repository **Settings → Pages**.
4. Under the build/deployment source, choose deployment from a branch, select `main` and `/ (root)`, then save.
5. Open the published Pages URL shown by GitHub and check the page on desktop and mobile.
6. Add that URL to the Website section of your LinkedIn profile or your other profile page.

## Personalize before publishing

- Confirm that the displayed name and study-program wording are correct.
- Add your real GitHub and LinkedIn profile URLs in the Contact & Links section of `index.html`.
- Replace the project status with the actual stage of work.
- Once testing is complete, add the `.pkt` file, configuration notes, screenshots, test results, and final report to the repository. Link to those files from the page.
- Never upload company network diagrams, credentials, private IP plans, customer information, or internal configuration without written permission. Use only your own lab files and fictional data.

## Suggested repository structure after the lab is complete

```text
.
├── index.html
├── README.md
├── assets/
│   └── network-topology.svg
├── project-files/
│   ├── Small-Office-Network-Final.pkt
│   ├── router-configuration.txt
│   └── switch-configuration.txt
├── documentation/
│   ├── IP-Addressing-Plan.xlsx
│   ├── Testing-Results.xlsx
│   └── Final-Report.pdf
└── evidence/
    ├── vlan-output.png
    ├── dhcp-test.png
    ├── guest-acl-test.png
    └── nat-test.png
```
