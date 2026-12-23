# Intune Plans, Licensing, MDM Scope & Entra Join Types (Class 4)

> **Cloud UEM (SaaS)** | **Focus:** MDM + MAM (WIP) | **Identity:** Microsoft Entra ID | **Portal:** [`intune.microsoft.com`](https://intune.microsoft.com/) (`aka.ms/in`)

> **Sources Covered:** `4. Intune plan-part1.mp4`, `4. Intune plan-part2.mp4`, `4. Intune plan-part3.mp4`, and `CamScanner 24-12-2026 00.32.pdf`

---

## Table of Contents

- [1. What Is Microsoft Intune? (MDM vs. MAM / WIP)](#1-what-is-microsoft-intune-mdm-vs-mam--wip)
- [2. Advantages by Stakeholder](#2-advantages-by-stakeholder)
- [3. Intune Plans & Licensing](#3-intune-plans--licensing)
- [4. Supported Platforms, Browsers & MDM Landscape](#4-supported-platforms-browsers--mdm-landscape)
- [5. Prerequisites, MDM User Scope & Entra Join Types](#5-prerequisites-mdm-user-scope--entra-join-types)
- [6. Device Lifecycle, Proactive Remediation & Next Step](#6-device-lifecycle-proactive-remediation--next-step)

---

## 1. What Is Microsoft Intune? (MDM vs. MAM / WIP)

**Microsoft Intune** is a cloud-based service focusing on **Mobile Device Management (MDM)** and **Mobile Application Management (MAM)** / **Windows Information Protection (WIP)**, integrated with **Microsoft Entra ID (Azure AD)** to control who has access and what they can access.

| Model / Category | Scope & Behavior |
| :--- | :--- |
| **MDM (Mobile Device Management)** | Manages **both the entire device and its applications** |
| **MAM / WIP (Mobile Application Management)** | Focuses on **managing applications** without managing the underlying personal device |
| **Managed Applications** | Applications deployed through Intune or downloaded from the company site/portal |
| **Unmanaged Applications** | Applications not managed by Microsoft Intune |

---

## 2. Advantages by Stakeholder

- **Organization:** Protect company resources, allow/deny access (Conditional Access), centralized control, cost-effective operations, compliance, organizational reporting, and secure business access for employees.
- **Admin:** Centralized device/application management, user management, patch management, printer and network drive configuration/mapping, operational reports, remote operations, and **proactive remediation**.
- **User:** Higher productivity and ability to access corporate resources securely from any device.

---

## 3. Intune Plans & Licensing

> [!NOTE]
> Every deployment requires **Microsoft Intune Plan 1** (standalone ~₹655) alongside a **Microsoft 365 / Entra ID** subscription.

### Included in Microsoft 365 Suites

| Category | Included Suites & Notes |
| :--- | :--- |
| **Enterprise** | **M365 E5** (83 services) & **M365 E3** *(Microsoft also offers AI-powered **E7** with Copilot Studio, and recently increased M365 E5 pricing by $5 to bundle advanced add-on capabilities)* |
| **SMB** | **M365 Business Premium** (53 services; activates Windows Enterprise upon sign-in) |
| **Field Service / Frontline** | **M365 F1** & **M365 F3** |
| **Government** | **M365 Government G5** & **G3** |
| **Education** | **Microsoft Intune for Education** |

### Add-On Tiers

- **Intune Plan 2:** Used primarily for industrial instruments, boilers, handheld devices, and scanners.
- **Intune Suite:** Unifies advanced capabilities including **Remote Help**, **Tunnel support**, **Endpoint Privilege Management (EPM)**, **Advanced Analytics**, **Firmware Over-the-Air (FOTA) updates**, and **Enterprise App Management**.

---

## 4. Supported Platforms, Browsers & MDM Landscape

- **Supported OS:** **iOS**, **Android**, **Windows**, **macOS**, and **Linux**.
- **Supported Web Browsers:** **Microsoft Edge**, **Google Chrome**, **Mozilla Firefox**, and **Safari**.
- **Top MDM Solutions (Market Context):** Microsoft Intune, AirWatch by Omnissa, AppTec360 MDM, FENCE-Mobile, Hexnode UEM, Miradore Online, KACE Cloud, ManageEngine MDM, and Mobile Manager.

---

## 5. Prerequisites, MDM User Scope & Entra Join Types

### Environment Prerequisites

- Intune subscription + **Microsoft 365 / Entra ID** subscription.
- Configured **MDM / MAM (WIP) user scope**.
- **Apple APNs Certificate** (required only for Apple devices).
- **Entra ID Connect** (required for on-premises/hybrid environments).

### MDM User Scope (`None` | `Some` | `All`) — Automatic Enrollment

```mermaid
flowchart LR
    Entra["User Registers or Joins Device in Entra ID"] --> Scope{"MDM User Scope"}
    Scope -->|None| NoEnroll["Registers/Joins Entra ID only\nNo auto-enroll in Intune"]
    Scope -->|Some| GroupCheck{"In Targeted Group?"}
    GroupCheck -->|Yes| AutoEnroll1["Auto-enrolls into Intune"]
    GroupCheck -->|No| NoEnroll2["Registers in Entra only\nNo auto-enroll in Intune"]
    Scope -->|All| AutoEnroll2["All licensed users\nauto-enroll into Intune"]
```

| MDM User Scope | Automatic Enrollment Behavior |
| :--- | :--- |
| **None** | Devices register or join Entra ID, but do **not** auto-enroll into Intune |
| **Some** | Only users in the targeted group auto-enroll into Intune upon Entra registration/join (other users can register in Entra, but will not auto-enroll in Intune) |
| **All** | All licensed users auto-enroll into Intune automatically when registering or joining Entra ID |

### Three Entra Join Types

*(Visible in Intune under `Devices > Windows` via the **Join type** column)*

```mermaid
flowchart TD
    Devices["Devices > Windows (Join type column)"] --> Reg["Entra Registered\nPersonal device + Personal ID"]
    Devices --> Join["Entra Joined\nCorporate device + Corporate ID"]
    Devices --> Hybrid["Hybrid Entra Joined\nCorporate device joined to Local AD\n+ synced to Entra Join"]
```

| Join Type | Device & Identity Model |
| :--- | :--- |
| **Entra Registered** | Personal device using a **Personal ID** |
| **Entra Joined** | Corporate device using a **Corporate ID** |
| **Hybrid Entra Joined** | Corporate device joined to **Local AD** and synced to **Entra Join** |

---

## 6. Device Lifecycle, Proactive Remediation & Next Step

```mermaid
flowchart LR
    E["1. Enroll"] --> C["2. Configure\n(Settings, wallpaper, block camera/USB, power/sleep)"]
    C --> P["3. Protect"]
    P --> R["4. Retire"]
```

- **Device Management Lifecycle:** `Enroll` → `Configure` (apply settings, wallpaper, block camera/USB, power/sleep settings) → `Protect` → `Retire`.
- **Proactive Remediation & Scripts:** Used whenever a requirement cannot be achieved through Intune's default settings (e.g., displaying a warning popup asking users to reboot if their machine hasn't restarted for *X* days).

> [!TIP]
> **Portals & Next Topic:** Access the console at [`intune.microsoft.com`](https://intune.microsoft.com/) (`aka.ms/in`). Next up: **Device Enrollment (Self)** — connecting a test machine into Intune.
