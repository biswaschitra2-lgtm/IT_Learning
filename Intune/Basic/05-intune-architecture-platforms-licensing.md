# Module 5: Architecture, Platforms, Prerequisites & Licensing

> **Series:** Microsoft Intune Device Management Essentials (5 of 5)
> **Navigation:** [← Module 4](./04-intune-lifecycles-and-admin-map.md) | [Index](./00-intune-modules-README.md)

![Microsoft Intune Cloud Architecture & Ecosystem Integrations](./intune_architecture_ecosystem.png)

---

## Architecture, Platforms & Prerequisites

```mermaid
flowchart LR
    Admin["Web Console"] -->|Graph API| Intune["Microsoft Intune (Azure)"]
    Intune <-->|Group Targeting & Compliance| Entra["Microsoft Entra ID (Conditional Access)"]
    Entra -->|Auth & Access| Apps["SaaS Apps & Microsoft 365"]
    Intune <-->|Threat & Compliance| MTD["Mobile Threat Defense / NAC / Tunnel"]
    Intune <-->|Co-Management| SCCM["Microsoft Configuration Manager"]
    Intune <-->|Patching| WUfB["Windows Update for Business"]
    Intune <-->|Security| Defender["Microsoft Defender for Endpoint"]
```

- **Cloud Architecture:** Azure-hosted Intune connects to the Web Console via **Graph API** and exchanges group targeting & compliance state with **Microsoft Entra ID** (**Conditional Access**). Integrates with MTD connectors, NAC partners, Microsoft Tunnel, Windows Update for Business, ConfigMgr, Defender for Endpoint, and App Stores/LOB repositories.
- **Supported OS & Browsers:** **iOS**, **Android**, **Windows** (10 & 11), and **macOS** *(plus **Linux** & **Windows Server** in the Defender/MDM architecture; **tvOS is not supported**)*. Admin browsers: latest **Edge**, **Safari (Mac only)**, **Chrome**, **Firefox**.
- **Prerequisites & Cert:** EMS/Intune + M365 subscription, configured **MDM/MAM (WIP) user scope** *(note: creating new WIP-ME policies is no longer supported)*, **Apple APNs Certificate**, and **Entra ID Connect + ODJ Connector**. Aligned certification: **`MD-102`**.

---

## Licensing Tiers (Annual Commitment, INR/User/Month + GST)

| Plan | Price | Scope & Included Suites |
| :--- | :--- | :--- |
| **Microsoft Intune Plan 1** | ₹665.00 | Core cloud UEM; **included** with M365 E3, E5, F1, F3, Business Premium (incl. non-Teams variants), EMS E3/E5, Government G3/G5, and Intune for Education |
| **Microsoft Intune Plan 2** | ₹335.00 | Add-on to Plan 1 for advanced endpoint management (also included in Intune Suite) |
| **Microsoft Intune Suite** | ₹830.00 | Add-on to Plan 1 unifying advanced management & security (Remote Help, EPM, advanced analytics; includes Plan 2) |

---

## Stakeholder Value & Key Milestones (2011–2024)

| Year | Milestone | Key Breakthrough |
| :--- | :--- | :--- |
| **2011–2016** | v1 → Mobile → AAD → MAM | 2011 Windows Intune; 2014 iOS/Android/WinPhone; 2015 Azure AD; 2016 EMS & MAM without enrollment |
| **2017–2020** | Hybrid & Zero-Touch Era | 2017 Co-management (SCCM + Intune); 2018 Windows Autopilot; 2019 Endpoint Analytics; 2020 Endpoint Manager |
| **2021–2024** | Suite, AI & Zero Trust | 2021 Security/RBAC boost; 2022 Intune Suite (Remote Help, EPM); 2023 AI-driven insights; 2024 Cloud-first & Zero Trust |
