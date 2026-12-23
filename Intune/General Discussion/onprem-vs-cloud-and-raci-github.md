# On-Premises vs. Cloud Device Management & RACI

> **Topics:** On-Premises (SCCM) vs. Cloud (Microsoft Intune) | VPN & Network Infrastructure | RACI

A concise, GitHub-ready reference note covering on-premises vs. cloud-based device management, network team infrastructure responsibilities, and the RACI model.

---

## Table of Contents

- [1. On-Premises vs. Cloud-Based Device Management](#1-on-premises-vs-cloud-based-device-management)
- [2. Network Infrastructure Ownership](#2-network-infrastructure-ownership)
- [3. RACI Model](#3-raci-model)

---

## 1. On-Premises vs. Cloud-Based Device Management

- **On-Premises Device Management:** **SCCM** (*System Center Configuration Manager*)
- **Cloud-Based Device Management:** **Microsoft Intune**
- **VPN (Virtual Private Network):** Needed when a user must access company data while outside the on-premises corporate network.

```mermaid
flowchart LR
    User["Remote User / Device"] -->|"On-Premises (SCCM)"| VPN["Requires VPN + On-Prem Infra"]
    VPN --> Corp["Company-Issued Devices Only"]
    User -->|"Cloud-Based (Intune)"| Cloud["No VPN Needed / No On-Prem Infra"]
    Cloud --> AnyDev["Any Type of Device"]
```

| Dimension | On-Premises Device Management (SCCM) | Cloud-Based Device Management (Intune) |
| :--- | :--- | :--- |
| **Setup & Speed** | Time-consuming process | Easy and fast way to build management infrastructure |
| **Infrastructure** | On-premises infrastructure required | No on-premises infrastructure required |
| **Remote Devices** | Difficult to manage devices outside the company | Can manage and connect devices remotely |
| **VPN Requirement** | Needs a **VPN** | **No VPN needed** |
| **Device Eligibility** | Only company-issued devices can access company resources | Supports **any type of device** |

---

## 2. Network Infrastructure Ownership

> [!NOTE]
> **WDS** and **RADIUS Server** are managed by the **Network team**.

---

## 3. RACI Model

```mermaid
flowchart TD
    RACI["RACI"] --> R["Responsible"]
    RACI --> A["Accountable"]
    RACI --> C["Consult"]
    RACI --> I["Informed"]
```

- **R:** Responsible
- **A:** Accountable
- **C:** Consult
- **I:** Informed
