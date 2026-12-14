# Module 1: Microsoft Intune & Cloud vs. On-Premises

> **Series:** Microsoft Intune Device Management Essentials (1 of 5)
> **Navigation:** [Index](./00-intune-modules-README-v2.md) | [Next: Module 2 — Asset Management & Deployment →](./02-intune-asset-management-and-deployment-v2.md)

> [!NOTE]
> **Core Goal — Data Over Hardware:** Organizations manage endpoints primarily to **protect corporate data** rather than the physical device. A lost or stolen laptop creates far greater monetary and reputational damage if client details or project bids are exposed than the replacement cost of the hardware.

![Cloud-Based Management (Intune) vs. On-Premises Infrastructure (SCCM)](./intune_cloud_vs_onprem.png)

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises Management (e.g., SCCM)"]
        direction TB
        S1["Physical Servers + 24/7 AC & Power"] --> S2["VPN Required for Remote Access"] --> S3["Company-Issued Devices Only"]
    end

    subgraph Cloud["Cloud-Based Management (Microsoft Intune)"]
        direction TB
        C1["SaaS on Microsoft Azure (Zero On-Prem Servers)"] --> C2["Internet Only (No VPN Needed)"] --> C3["Corporate + Personal (BYOD) Devices"]
    end

    Cloud --> Goal["Core Goal: Protect Corporate Data & Restrict Unauthorized Access"]
```

---

## What Is Microsoft Intune?

**Microsoft Intune** is a cloud-based **Software as a Service (SaaS)** unified endpoint management (UEM) platform running on **Microsoft Azure** (Microsoft's cloud alongside Google Cloud and AWS). It focuses on **Mobile Device Management (MDM)** and **Mobile Application Management (MAM / WIP)** and integrates with **Microsoft Entra ID** (formerly Azure Active Directory) to manage laptops, desktops, mobile devices, servers, and shared drives.

- **Restrict Unauthorized Access:** Prevents unauthorized users from reaching corporate resources.
- **Protect Sensitive Data:** Secures business data across corporate and personal devices.
- **Granular User Permissions:** Defines what employees can do, how they can do it, and when.

---

## On-Premises (SCCM) vs. Cloud-Based (Intune)

Traditional on-premises management (e.g., **SCCM**) requires building and maintaining physical server rooms (like buying land and building a house from scratch), whereas **Intune** operates like moving into a ready-to-use apartment or using Gmail—Microsoft manages the backend Azure infrastructure.

| Dimension | On-Premises (e.g., SCCM) | Cloud-Based (Microsoft Intune) |
| :--- | :--- | :--- |
| **Infrastructure & Setup** | Time-consuming; requires servers, 24/7 AC, power backup, physical security, and high-speed internet | Fast and easy to deploy; SaaS on **Microsoft Azure** with zero on-prem infrastructure |
| **Remote Connectivity** | Difficult outside the corporate network; requires a **VPN** (private authorized channel) | Manages devices anywhere over the internet; **no VPN needed** |
| **Device Eligibility** | Typically restricted to company-issued devices | Supports both corporate and personal (**BYOD**) devices |
| **Cost Profile** | High upfront capital and ongoing maintenance overhead | Cost-effective, subscription-based SaaS model |

---

**Next:** [Module 2: Asset Management & Deployment →](./02-intune-asset-management-and-deployment-v2.md)
