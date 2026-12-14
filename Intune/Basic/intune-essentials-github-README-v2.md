# Microsoft Intune Essentials: Study Note & Quick-Reference Cheat Sheet

> **Cloud-First UEM** | **Certification:** `MD-102` | **Platforms:** Windows, macOS, iOS, Android

A quick-reference study guide and cheat sheet for **Microsoft Intune**—a cloud-based Unified Endpoint Management (UEM) service running on **Microsoft Azure** that manages, secures, and maintains laptops, desktops, mobile devices, servers, and shared drives over the internet. Focused on **Mobile Device Management (MDM)** and **Mobile Application Management (MAM)** (including Windows Information Protection / WIP), Intune integrates with **Microsoft Entra ID** (formerly Azure Active Directory) to control who accesses corporate resources and under what conditions.

---

## Table of Contents

- [1. Core Concept: Cloud-Based vs. On-Premises](#1-core-concept-cloud-based-vs-on-premises)
- [2. The Four Pillars of Microsoft Intune](#2-the-four-pillars-of-microsoft-intune)
  - [2.1 Asset Management](#21-asset-management)
  - [2.2 Deployment & Co-Management](#22-deployment--co-management)
  - [2.3 Compliance & Configuration Policies](#23-compliance--configuration-policies)
  - [2.4 Security](#24-security)
- [3. Device & Application Lifecycles](#3-device--application-lifecycles)
- [4. Intune Admin Center Quick-Reference Map](#4-intune-admin-center-quick-reference-map)
- [5. Architecture, Prerequisites, Platforms & Licensing](#5-architecture-prerequisites-platforms--licensing)
- [6. Stakeholder Value & Intune Evolution (2011–2024)](#6-stakeholder-value--intune-evolution-20112024)

---

## 1. Core Concept: Cloud-Based vs. On-Premises

> [!NOTE]
> Organizations manage endpoints primarily to **protect corporate data** rather than the physical hardware itself. A lost or stolen laptop creates far greater monetary and reputational damage if sensitive client details or project bids are exposed than the replacement cost of the device.

![Cloud Management (Microsoft Intune) vs. On-Premises (SCCM)](./intune_cloud_vs_onprem.png)

Historically, organizations relied on on-premises tools such as **Microsoft System Center Configuration Manager (SCCM)**, which required purchasing servers, maintaining 24/7 power, cooling, physical security, and high-speed internet, and forcing remote employees to connect via a **VPN**. Intune operates as a **Software as a Service (SaaS)** platform hosted in Microsoft Azure, eliminating on-premises infrastructure overhead.

| Dimension | On-Premises Management (e.g., SCCM) | Cloud-Based Management (Microsoft Intune) |
| :--- | :--- | :--- |
| **Infrastructure & Setup** | Time-consuming; requires on-prem servers, 24/7 AC, power backup, and dedicated maintenance | Fast and easy to deploy; no on-premises infrastructure required (managed by Microsoft in Azure) |
| **Remote Connectivity** | Difficult to manage devices outside the corporate network; requires a **VPN** | Manages devices anywhere over the internet; **no VPN needed** |
| **Device Eligibility** | Typically restricted to company-issued devices | Any device type (corporate or personal/BYOD) can access resources securely |
| **Cost Profile** | High upfront capital and ongoing maintenance overhead | Cost-effective, subscription-based SaaS model |

---

## 2. The Four Pillars of Microsoft Intune

![Overview of Microsoft Intune Four Pillars](./intune_four_pillars.png)

### 2.1 Asset Management

Asset management gives IT visibility into every **Hardware and Software Inventory** component across the fleet—including RAM (e.g., 16 GB), manufacturer/model, free disk space, BitLocker encryption status, and installed applications (e.g., Google Chrome, Mozilla Firefox, VLC Media Player, antivirus tools, Cisco AnyConnect, ServiceNow)—to drive three core actions:

1. **Software Vulnerability Remediation:** Flag outdated software (e.g., v3.2 when v5.2 is available) with security loopholes (**vulnerabilities**) so it can be updated.
2. **Unapproved Software Removal:** Detect unauthorized or malicious applications (such as WhatsApp on a corporate laptop) for uninstallation.
3. **Hardware Compatibility Planning:** Identify older hardware unable to support upcoming OS or software upgrades.

**Remote Help Tool:** Enables IT to take remote control of managed or co-managed devices (with the Remote Help app installed), similar to TeamViewer, AnyDesk, Windows Quick Assist, or Microsoft Remote Access:
- **Attended mode:** The user is physically present and shares a security code.
- **Unattended mode:** No user is present; IT connects directly using RDP services.

### 2.2 Deployment & Co-Management

Centralized deployment pushes apps, OS updates, and full device builds across any scale (1,000 to 10 million+ devices). Self-service licensed apps are published to the **Company Portal** for employees to request and install.

| Deployment Mechanism | What It Does | Key Details |
| :--- | :--- | :--- |
| **Application Management** | Installs, updates, and removes apps across user/device groups | Supports Win32, MSI, Microsoft 365 Apps, and iOS/Android apps (`Apps > All apps`) |
| **Microsoft Store for Business Apps** | Deploys Store applications directly to Windows devices | Functions like Google Play Store for Windows |
| **Windows & O365 Update Management (Patching)** | Automates monthly security and quality patching | Patches release on the **second Tuesday of every month**; users can temporarily delay restarts, but installation is mandatory. Run `winver` to check OS build/patch version (e.g., `Windows 11 2620 9550`). |
| **Feature Update** | Upgrades the OS to a newer major release | Moves devices from Windows 10 to Windows 11 (or future releases) |
| **Autopatch** | Automatically handles Windows and feature updates | Eliminates manual update orchestration |
| **Windows Autopilot** | Zero-touch provisioning for production-ready devices | Vendors (Dell, HP, Lenovo) ship directly to remote users; connecting to the internet and signing in installs global policies (Office, Zscaler, VPN) and role-specific apps (HR, IT, Finance) |

### 2.3 Compliance & Configuration Policies

![Compliance Policies vs. Configuration Profiles, Co-Management, Endpoint Analytics & RBAC](./intune_compliance_vs_config.png)

> [!IMPORTANT]
> **Key Interview Distinction — Compliance vs. Configuration:**
> - **Compliance Settings** *evaluate and report* devices against a baseline (e.g., requiring Windows 11 or a minimum 6-character password) and classify them as **Compliant** or **Non-Compliant**. They **do not fix** non-compliant devices on their own.
> - **Configuration Management (Profiles)** *actively enforce and remediate*—such as configuring sleep time, wallpaper, or forcing users with short passwords to reset them to meet the minimum length.

Additional tools in this pillar:
- **PowerShell Scripts:** Automate or configure settings not natively available in Intune out of the box.
- **Co-Management:** Hybrid transition bridge where **SCCM and Intune** manage a device simultaneously, shifting **seven workloads** (such as Windows Update for Business patching) incrementally until SCCM can be retired.
- **Endpoint Analytics:** Reporting and recommendation engine aligned with **Experience Management (XMO)** that diagnoses performance issues (e.g., 5-minute vs. 2-minute boot times, or repeated Microsoft Teams crashes) and recommends fixes (app upgrades, battery/SSD replacements, or resolving policy conflicts).

### 2.4 Security

- **Role-Based Access Control (RBAC):** Separates administrative permissions—such as **Read-only** vs. **Read/Write**—and isolates duties across Intune, Entra ID, SharePoint, OneDrive, and Defender teams.
- **Reporting:** Tracks administrative action outcomes (e.g., success vs. failure counts for a 50-machine Google Chrome deployment).
- **Monitoring:** Continuous visibility into deployment status, **device health monitoring**, and **Intune license monitoring**.

---

## 3. Device & Application Lifecycles

![MDM Device and App Lifecycles](./intune_lifecycles.png)

```mermaid
flowchart LR
    subgraph MDM["MDM Device Lifecycle"]
        direction LR
        D1["1. Enroll"] --> D2["2. Configure"] --> D3["3. Protect"] --> D4["4. Retire"]
    end

    subgraph MAM["App Lifecycle"]
        direction LR
        A1["1. Add"] --> A2["2. Deploy"] --> A3["3. Configure"] --> A4["4. Protect"] --> A5["5. Retire"]
    end
```

- **MDM Device Lifecycle:** **Enroll** (Autopilot, Apple ADE, Android Enterprise, BYOD) → **Configure** (profiles, resource access, Windows PC policies) → **Protect** (MFA, Windows Hello for Business, protection policies) → **Retire** (decommission and remove corporate access).
- **App Lifecycle:** **Add** (register & assign to groups) → **Deploy** (push to targets) → **Configure** (launch settings & app updates) → **Protect** (Conditional Access & MAM App Protection Policies enabling **selective wipe** of org data only) → **Retire** (remove outdated apps).

---

## 4. Intune Admin Center Quick-Reference Map

Portals: [`intune.microsoft.com`](https://intune.microsoft.com/) | [`entra.microsoft.com`](https://entra.microsoft.com/) | [`admin.microsoft.com`](https://admin.microsoft.com/)

<details>
<summary><strong>Click to expand the 11-Capability Admin Center Lookup Table</strong></summary>

| Capability | What It Means | Intune Feature / Admin Center Location |
| :--- | :--- | :--- |
| **Device Enroll** | Bringing devices under management | Windows Autopilot, Apple ADE, Android Enterprise, BYOD enrollment (`Devices > Enrollment`) |
| **Device Configuration** | Pushing settings (Wi-Fi, VPN, certificates, restrictions) | Configuration profiles, Settings Catalog (`Devices > Configuration`) |
| **GPO / Policy Integration** | Bridging on-prem Group Policy with cloud management | Group Policy analytics, hybrid Azure AD join, co-management with ConfigMgr |
| **Security Management** | Protecting devices and corporate data | Compliance policies, security baselines, Defender integration, app protection policies (`Endpoint security`) |
| **Remote Action** | Managing devices without physical access | Sync, restart, lock, passcode reset, retire, wipe, Autopilot reset (`Devices > All devices`) |
| **Apps Management** | Deploying, updating, and removing apps | Win32, MSI, Store, M365 Apps, iOS/Android apps (`Apps > All apps`) |
| **Patch Management** | Keeping OS and software up to date | Windows Update for Business rings, feature/quality update policies, driver updates (`Devices > Windows updates`) |
| **Access Management** | Controlling who can reach corporate resources | Conditional Access with device compliance (`Entra admin center`) |
| **Reporting** | Visibility into fleet health and status | Intune reports, Endpoint Analytics, Log Analytics (`Reports`) |
| **Assets Management** | Inventory of devices and their details | Hardware inventory, OS version, ownership, primary user (`Devices > All devices`) |
| **Audit** | Tracking admin actions and changes | Audit logs (`Tenant administration > Audit logs`) |

</details>

---

## 5. Architecture, Prerequisites, Platforms & Licensing

### Architecture & Integrations

![Microsoft Intune Cloud Architecture and Ecosystem](./intune_architecture_ecosystem.png)

The **Microsoft Intune service** runs in Azure and connects to administrators via a **Web console** backed by the **Graph API**. Intune exchanges group targeting and device compliance results with **Microsoft Entra ID**, which enforces **Conditional Access** before allowing users to reach SaaS apps or Microsoft 365 / Office 365. Key integrations include:
- **Mobile Threat Defense connectors** (threat assessment & compliance calculation)
- **Network Access Control partners** & **Microsoft Tunnel** (on-premises network access)
- **Windows Update for Business** (OS patching) & **Microsoft Configuration Manager** (co-management)
- **Microsoft Defender for Endpoint** (endpoint security across Windows, Windows Server, macOS, and Linux)
- **App Stores & Repositories:** Apple App Store, Google Play Store / Managed Google Play, Microsoft Store, Custom Web apps, and Line-of-Business (LOB) apps

### Supported Platforms & Prerequisites
- **Supported Platforms:** **iOS**, **Android**, **Windows** (Windows 10 & 11), and **macOS** (with **Linux** and **Windows Server** in the product family architecture for MDM/Defender-managed devices; **tvOS is not supported**).
- **Supported Admin Browsers:** Latest versions of **Microsoft Edge**, **Safari (Mac only)**, **Chrome**, and **Firefox**.
- **Prerequisites:**
  - **EMS** or **Microsoft Intune** subscription + **Microsoft 365** subscription
  - Configured **MDM/MAM (WIP) user scope** (`None`, `Some`, or `All`) under `Devices | Enrollment` *(note: creating new WIP without enrollment policies, WIP-ME, is no longer supported)*
  - **Apple APNs Certificate** (for Apple device management)
  - **Entra ID Connect** & **ODJ (Offline Domain Join) Connector** (for hybrid identity/domain join)
- **Aligned Certification:** **MD-102**

### Licensing Tiers (Annual Commitment, User/Month)

| Plan | Price (INR, GST extra) | Scope & Included Suites |
| :--- | :--- | :--- |
| **Microsoft Intune Plan 1** | ₹665.00 | Core cloud-based UEM; **included** with Microsoft 365 E3, E5, F1, F3, Business Premium (including non-Teams variants), EMS E3/E5, Government G3/G5, and Microsoft Intune for Education |
| **Microsoft Intune Plan 2** | ₹335.00 | Add-on to Plan 1 for advanced endpoint management capabilities (also included in Intune Suite) |
| **Microsoft Intune Suite** | ₹830.00 | Add-on to Plan 1 unifying advanced endpoint management and security (Remote Help, EPM, advanced analytics; includes Plan 2) |

---

## 6. Stakeholder Value & Intune Evolution (2011–2024)

| Stakeholder | Key Benefits |
| :--- | :--- |
| **Admin** | Centralized control, device/app/patch management, printer & network drive mapping, configuration/compliance management, reporting, remote operations, and proactive remediation |
| **Organization** | Protects company resources, enforces Conditional Access, cost-effective operations, compliance assurance, and organizational reporting |
| **Users** | Securely access business resources from any device, boosting productivity |

<details>
<summary><strong>Click to expand Key Milestones (2011–2024)</strong></summary>

| Year | Milestone | Key Breakthrough |
| :--- | :--- | :--- |
| **2011** | Intune v1 launched | Windows Intune; cloud-based PC management (updates, AV, policies) |
| **2014** | Mobile support added | MDM for iOS, Android, and Windows Phone |
| **2015** | Azure AD integration | Identity-based device management |
| **2016** | EMS & MAM introduced | App protection (MAM) without device enrollment |
| **2017** | Co-management | SCCM + Intune working together |
| **2018** | Windows Autopilot | Zero-touch device provisioning |
| **2019** | Endpoint Analytics (early) | User experience insights |
| **2020** | Endpoint Manager | Unified Intune + ConfigMgr |
| **2021** | Security & RBAC boost | Stronger endpoint security policies |
| **2022** | Intune Suite | Advanced analytics, Remote Help, and EPM |
| **2023** | AI-driven insights | Smarter recommendations and reporting |
| **2024** | Cloud-first & Zero Trust | Focus on Windows 11, automation, and security |

</details>
