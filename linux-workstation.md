---
layout: default
title: Linux Workstation Build | A1Gh0st
permalink: /projects/linux-workstation/
---

<link rel="stylesheet" href="/assets/main.css">

<nav aria-label="Portfolio navigation" style="background-color:#101827; padding:15px; border:1px solid #00e5ff; border-radius:6px;">
  <a href="/" style="color:#00e5ff; background:transparent; text-decoration:none;">Home</a>
  &nbsp; | &nbsp;
  <a href="/about/" style="color:#00e5ff; background:transparent; text-decoration:none;">About A1Gh0st</a>
  &nbsp; | &nbsp;
  <a href="/projects/" style="color:#00e5ff; background:transparent; text-decoration:none;">Projects</a>
  &nbsp; | &nbsp;
  <a href="/thm-writeups/" style="color:#00e5ff; background:transparent; text-decoration:none;">TryHackMe Write-ups</a>
</nav>

<div class="a1-projects a1-lab">
<p class="a1-breadcrumb"><a href="/projects/">Projects</a> / Linux Workstation Build</p>
<div class="a1-lab-header">
  <p class="a1-kicker">PROJECT 003 / ENGINEERING FIELD REPORT / PEN SERIES</p>
  <h1>Linux Workstation Build</h1>
  <span class="a1-status" style="background:#143a38;color:#86f1d4;border-color:#297e79;">Baseline operational</span>
  <p class="a1-lead">Repurposing a Lenovo Legion Y540 as an encrypted, dedicated Ubuntu workstation for authorized cybersecurity learning and technical projects.</p>
  <div class="a1-tags"><span>Ubuntu</span><span>Linux</span><span>LUKS2</span><span>UFW</span><span>Hardware</span></div>
</div>
</div>

## Project Overview

**Build report date:** December 1, 2026

The workstation was rebuilt from Windows into a single-OS Ubuntu 24.04.5 LTS environment. An encrypted NVMe system disk and a separate encrypted SATA lab disk provide the foundation for ongoing hands-on work.

## Hardware and system configuration

- Lenovo Legion Y540, Intel Core i7-9750H (6 cores / 12 threads)
- NVIDIA GeForce RTX 2060 Mobile, 6 GB VRAM
- 512 GB WD PC SN520 NVMe system disk
- 1 TB Seagate SATA lab disk
- Ubuntu 24.04.5 LTS, encrypted LVM system storage
- Separate LUKS2 and ext4 lab filesystem, persistent mount
- UFW baseline: deny incoming, allow outgoing
- NVIDIA driver validated

## Verified outcomes

The report records successful encrypted Ubuntu boot, manual and post-reboot lab storage mounting, firewall activation, kernel updates and NVIDIA graphics validation. It also documents failed commands and troubleshooting, rather than presenting the build as error-free.

## Full engineering field report

The corrected PDF documents hardware discovery, drive preparation, Ubuntu installation, encrypted storage, system configuration, photographic evidence, a chronological command log, an alphabetical command dictionary and a reproducible walkthrough.

{% assign report = site.static_files | where: "name", "A1Gh0st_Linux_Workstation_Build_Report_Corrected.pdf" | first %}
{% unless report %}
{% assign report = site.static_files | where: "name", "A1Gh0st_Linux_Workstation_Build_Report_Text_Edition.pdf" | first %}
{% endunless %}
{% if report %}
{% if report.name contains "Text_Edition" %}
<p><strong>Text edition:</strong> All 33 source pages are represented, with the written report and figure captions. Original photographs and page design are omitted. The original illustrated PDF has not yet been uploaded.</p>
{% endif %}
<iframe
  src="{{ report.path | relative_url }}"
  width="100%"
  height="750"
  style="border:1px solid #00e5ff; border-radius:8px;"
  title="A1Gh0st Linux Workstation Build Report">
</iframe>

<p><a href="{{ report.path | relative_url }}" target="_blank" rel="noopener noreferrer">Open Full Report in New Tab</a></p>

<h2>Download</h2>
<p><a href="{{ report.path | relative_url }}" download>Download Full Report (PDF)</a></p>
{% else %}
<p>The PDF is pending upload.</p>
{% endif %}

**Safety note:** The report contains destructive storage commands. Only use them on drives you own, intend to erase, and have backed up. Verify device identifiers before execution.

## Remaining work

The workstation baseline is operational, not a comprehensive security audit. Recovery/header backups, Secure Boot status, clock synchronization verification and further hardening remain follow-up work in the report. The separate Nexus 5X mobile lab project is outside this report's scope.

---

[Back to Projects](/projects/)

**A1Gh0st**  
*Learning. Practicing. Documenting.*
