# Module 2: Asset Management & Deployment

> **Series:** Microsoft Intune Device Management Essentials (2 of 5) — *Pillars 1 & 2*
> **Navigation:** [← Module 1](./01-intune-cloud-vs-onprem-v2.md) | [Index](./00-intune-modules-README-v2.md) | [Next: Module 3 — Compliance, Config & Security →](./03-intune-compliance-config-and-security-v2.md)

![The Four Operational Pillars of Microsoft Intune](./intune_four_pillars.png)

```mermaid
flowchart LR
    subgraph P1["Pillar 1: Asset Management"]
        direction TB
        Inv["Hardware & Software Inventory\n(RAM, Disk, BitLocker, Apps)"] --> Act1["Patch Vulnerabilities"]
        Inv --> Act2["Remove Unapproved Apps"]
        Inv --> Act3["Plan Hardware Upgrades"]
        RH["Remote Help Tool"] --> RH1["Attended (Security Code)"]
        RH --> RH2["Unattended (RDP)"]
    end

    subgraph P2["Pillar 2: Windows Autopilot (Zero-Touch)"]
        direction TB
        V["Vendor Ships Device\n(Dell, HP, Lenovo)"] --> U["User Connects & Signs In"] --> G["Global Policies\n(Office, Zscaler, VPN)"] --> R["Role-Specific Apps\n(HR, IT, Finance)"]
    end
```

---

## Pillar 1: Asset Management

Asset management collects **Hardware & Software Inventory**—including RAM (e.g., 16 GB), manufacturer/model, free disk space, BitLocker encryption status, and installed applications (Chrome, Firefox, VLC, antivirus, Cisco AnyConnect, ServiceNow)—to drive three actions:

- **Patch Vulnerabilities:** Flag outdated software (e.g., v3.2 when v5.2 is released) containing security loopholes (**vulnerabilities**) and update it.
- **Remove Unapproved Apps:** Detect unauthorized or malicious software (such as WhatsApp on a corporate laptop) and uninstall it.
- **Plan Hardware Upgrades:** Identify older hardware that cannot support upcoming OS or software upgrades.
- **Remote Help Tool:** Provides remote control of managed/co-managed devices (like TeamViewer, AnyDesk, Quick Assist, or Microsoft Remote Access) in **Attended Mode** (user shares a security code) or **Unattended Mode** (IT connects directly via RDP).

---

## Pillar 2: Deployment & Co-Management

Centralized deployment pushes apps, patches, and full device builds to **1,000 or 10 million+ devices**. Self-service licensed apps are published to the **Company Portal** for users to request and install.

| Deployment Mechanism | What It Does | Key Operational Details |
| :--- | :--- | :--- |
| **Application Management** | Installs, updates, and removes apps across groups | Supports Win32, MSI, Microsoft 365 Apps, and iOS/Android (`Apps > All apps`) |
| **Microsoft Store for Business** | Deploys Store apps directly to Windows devices | Functions like Google Play Store for Windows |
| **Windows & O365 Patching** | Automates monthly security & quality updates | Patches release on the **2nd Tuesday of every month**; users can delay restarts briefly, but install is mandatory. Run `winver` to check build (e.g., `Windows 11 2620 9550`) |
| **Feature Update** | Upgrades the OS to a newer major release | Moves devices from Windows 10 to Windows 11 (or newer) |
| **Autopatch** | Automatically handles Windows & feature updates | Eliminates manual update orchestration |
| **Windows Autopilot** | Zero-touch provisioning for new devices | Vendors (Dell, HP, Lenovo) ship directly to remote users; signing in over the internet auto-installs **global policies** (Office, Zscaler, VPN) and **role-specific apps** (HR, IT, Finance) |

---

**Next:** [Module 3: Compliance, Configuration & Security →](./03-intune-compliance-config-and-security-v2.md)
