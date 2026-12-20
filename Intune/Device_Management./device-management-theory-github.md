# Device Management Theory & Microsoft Intune Evolution (Class 2 Notes)

> **Sources Covered:** `2. Device Management Theory (Parts 1–3)` & `class-2.pdf` | **Format:** GitHub-Flavored Markdown

---

## Table of Contents

- [1. What Is Device Management?](#1-what-is-device-management)
- [2. Why Device Management Matters & Core Needs](#2-why-device-management-matters--core-needs)
- [3. Key Device Management Capabilities](#3-key-device-management-capabilities)
  - [GPO vs. Intune Configuration & Conflict Resolution](#gpo-vs-intune-configuration--conflict-resolution)
  - [Remote Actions & Immutable Audit Logs](#remote-actions--immutable-audit-logs)
- [4. Short History of Microsoft Intune (2011–2024)](#4-short-history-of-microsoft-intune-20112024)
- [5. Zero Trust & Least-Privilege Security](#5-zero-trust--least-privilege-security)

---

## 1. What Is Device Management?

**Device Management** is the process of managing the **implementation, operation, and maintenance** of **physical and/or virtual devices** (such as laptops, desktops, Android, iOS, macOS, and virtual machines like **AVD / Cloud PC**).

- **Tool-Agnostic Concept:** Device management is not limited to Microsoft Intune or MDM alone—traditional tools like **SCCM** also perform device management.
- **Device Lifecycle Analogy:** Just like a human lifecycle from birth to old age, every corporate device moves through stages from **purchase** through configuration, operation, updates, and eventual **retirement/discard**.
- **Platforms Managed by Intune:** **Windows** (Windows 10/11), **Linux**, **Android**, **iOS**, and **macOS**.

> [!TIP]
> **Properties Catalog vs. PowerShell for Registry Collection:**
> Intune's **Properties Catalog** can pull device details (including registry data) on a **per-device** basis, but there is **no built-in option** to collect registry data across **all devices** at once. To gather registry data fleet-wide, administrators must use **PowerShell scripts and Remediations**.

---

## 2. Why Device Management Matters & Core Needs

When an organization has devices spread globally (for example, 1,000 in India, 1,000 in the US, and 1,000 in China), IT needs a **single central console** to control everything—and **enrollment** is the mandatory first step before any device can be managed.

**Core Needs of Device Management:**
- Push **compliance policies**
- Push **patching** (OS and software updates)
- Push **configurations** (device settings & restrictions)
- **Vulnerability management**
- **Application management**
- **Hardware & software inventory** (asset lifecycle, ownership, OS version, end-of-life tracking)

---

## 3. Key Device Management Capabilities

```mermaid
flowchart LR
    Enroll["1. Device Enroll"] --> Config["2. Device Configuration<br/>(Wi-Fi, VPN, USB, Certs)"]
    Enroll --> GPO["3. GPO / Policy Integration<br/>(AD → Intune Migration)"]
    Config --> Sec["4. Security & Access<br/>(Compliance, Baselines, CA)"]
    Sec --> Ops["5. Remote Actions & Patching<br/>(Sync, Logs, Wipe, WUfB)"]
    Ops --> Audit["6. Reporting, Asset Mgmt & Audit<br/>(Immutable Logs)"]
```

| Capability | Key Operational Details |
| :--- | :--- |
| **Device Enroll** | Mandatory entry point before a device can be managed from the central console. |
| **Device Configuration** | Controls feature settings—Wi-Fi, VPN, certificates, wallpaper, Bluetooth, **USB/pen drive blocking**, printers, volume, camera, biometrics, and **blocking social media sites** (e.g., Facebook, LinkedIn, Twitter). |
| **GPO / Policy Integration** | Bridges on-premises **Active Directory Group Policy (GPO)** with Intune. Export AD GPOs into Intune to check MDM support percentage (e.g., 100% supported can migrate directly). |
| **Security Management** | Enforces compliance policies, security baselines, app protection policies, Windows Hello for Business, and Conditional Access. |
| **Remote Actions** | Perform actions without physical access: **Sync** (force immediate policy check-in), **Run Remediation**, **Collect Logs**, rotate **BitLocker** password, reset local admin password, **Restart**, **Remote Help** (attended/unattended), **Wipe/Remove Data**, or **Fresh Start/Keep Data**. |
| **Access Management** | Uses **Conditional Access** (e.g., allowing corporate access only from Indian IP addresses). Pure Conditional Access is typically owned by the **Entra / Cloud team**, while Intune admins pair it with **App Protection Policies**. |
| **Apps & Patch Management** | Deploy, update, and retire apps; keep OS and software patched. |
| **Asset Management & Reporting** | Track device ownership, OS versions, hardware end-of-life/replacement needs, and fleet health. |
| **Audit Logs** | Records every admin and user action (e.g., who deployed a breaking app or triggered a factory reset on a VIP device). |

### GPO vs. Intune Configuration & Conflict Resolution

> [!IMPORTANT]
> **AD GPO is the on-premises equivalent of Intune Device Configuration.**
> If a device receives conflicting policies from both **Active Directory (GPO)** and **Microsoft Intune**, **GPO wins by default**. To give Intune priority during migration, administrators must explicitly configure the **MDM Wins Over GPO** (`Intune Win Over GPO`) policy.

### Remote Actions & Immutable Audit Logs

> [!NOTE]
> **Audit Logs Cannot Be Deleted or Altered:**
> Unlike legacy on-premises tools (such as SCCM, where administrators could disable or clear logs), **Intune Audit Logs are immutable**. Admins cannot disable, modify, or delete them—preserving a permanent footprint of who created, modified, or triggered every policy, deployment, and remote reset.

---

## 4. Short History of Microsoft Intune (2011–2024)

```mermaid
timeline
    title Evolution of Microsoft Intune (2011–2024)
    2011 : Windows Intune (Agent-Based PC Management)
    2014 : Mobile Support (iOS, Android, Windows Phone)
    2015 : Azure AD (Entra ID) Integration
    2016 : App Protection Policies (MAM without Enrollment)
    2017 : Co-Management (SCCM + Intune)
    2018 : Windows Autopilot (Zero-Touch; surged in 2020 COVID)
    2019 : Endpoint Analytics (Performance Recommendations)
    2020 : Microsoft Endpoint Manager (Intune + ConfigMgr)
    2021 : Security & RBAC Boost
    2022 : Intune Suite (Remote Help, EPM, Adv. Analytics, Cloud PKI)
    2023 : AI-Driven Insights & Reporting
    2024 : Cloud-First & Zero Trust Architecture
```

| Year | Milestone | Key Shift / Details |
| :--- | :--- | :--- |
| **2011** | **Windows Intune** | Launched as a purely **agent-based** solution requiring a setup file on each PC. |
| **2014** | **Mobile OS Support** | Added MDM support for **iOS**, **Android**, and **Windows Phone**. |
| **2015** | **Azure AD Integration** | Connected Intune with Azure AD (Entra ID) for identity-based access and login. |
| **2016** | **App Protection (MAM)** | Introduced **App Protection Policies** to secure corporate app data **without device enrollment**. |
| **2017** | **Co-Management** | Enabled **SCCM + Intune** to manage devices together while shifting workloads gradually. |
| **2018** | **Windows Autopilot** | Introduced zero-touch provisioning (widely adopted during **2020 COVID-19** remote work). |
| **2019** | **Endpoint Analytics** | Early release providing **recommendations to boost device performance** and user experience. |
| **2020** | **Endpoint Manager** | Unified Intune and Configuration Manager branding. |
| **2021** | **Security & RBAC Boost** | Strengthened Role-Based Access Control and endpoint security policies. |
| **2022** | **Intune Suite** | Paid add-on tier (like a top-up over the base plan) adding **Remote Help**, **Advanced Analytics**, **Endpoint Privilege Management (EPM)**, 3rd-party app catalog, and **Cloud PKI**. |
| **2023** | **AI-Driven Insights** | Smarter AI-assisted reporting and recommendations. |
| **2024** | **Cloud-First & Zero Trust** | Full focus on **Zero Trust** validation before granting access to any corporate resource. |

---

## 5. Zero Trust & Least-Privilege Security

**Zero Trust** means **"Never trust, always verify"**—do not trust any user or device simply because it claims to be corporate-owned or inside the network. Instead, validate device authenticity and health across every angle before granting access by layering:

1. **Compliance Policies** (verify the device meets baseline health requirements)
2. **Conditional Access** (block or allow access dynamically based on user, device, and location)
3. **Configuration Profiles** (enforce corporate security and restriction settings)
4. **App Protection Policies** (protect corporate data inside applications)
5. **Endpoint Security Baselines** (harden OS and defender settings)
6. **RBAC Least-Privilege Access** (grant admins and users only the exact permissions required for their role)
