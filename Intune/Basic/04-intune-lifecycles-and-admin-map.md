# Module 4: Device & App Lifecycles + Admin Center Map

> **Series:** Microsoft Intune Device Management Essentials (4 of 5)
> **Navigation:** [← Module 3](./03-intune-compliance-config-and-security.md) | [Index](./00-intune-modules-README.md) | [Next: Module 5 — Architecture, Platforms & Licensing →](./05-intune-architecture-platforms-licensing.md)

![4-Stage MDM Device Lifecycle and 5-Stage App Lifecycle](./intune_lifecycles.png)

---

## Device & Application Lifecycles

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

- **MDM Device Lifecycle (4 Stages):** **1. Enroll** (Autopilot, Apple ADE, Android Enterprise, BYOD) → **2. Configure** (profiles, resource access, Windows PC policies) → **3. Protect** (MFA, Windows Hello for Business, protection policies) → **4. Retire** (decommission & remove corporate access).
- **App Lifecycle (5 Stages):** **1. Add** (register & assign to groups) → **2. Deploy** (push to targets) → **3. Configure** (launch settings & app updates) → **4. Protect** (Conditional Access + MAM App Protection enabling **selective wipe** of org data only) → **5. Retire** (remove outdated apps).

---

## Admin Center Quick-Reference Map

**Primary Portals:** [`intune.microsoft.com`](https://intune.microsoft.com/) | [`entra.microsoft.com`](https://entra.microsoft.com/) | [`admin.microsoft.com`](https://admin.microsoft.com/)

| Capability | What It Means | Intune Feature / Admin Center Location |
| :--- | :--- | :--- |
| **Device Enroll** | Bringing devices under management | Windows Autopilot, Apple ADE, Android Enterprise, BYOD (`Devices > Enrollment`) |
| **Device Configuration** | Pushing Wi-Fi, VPN, certs, restrictions | Configuration profiles, Settings Catalog (`Devices > Configuration`) |
| **GPO / Policy Integration** | Bridging on-prem GPO with cloud | Group Policy analytics, hybrid Azure AD join, co-management with ConfigMgr |
| **Security Management** | Protecting devices & corporate data | Compliance policies, security baselines, Defender, app protection (`Endpoint security`) |
| **Remote Action** | Managing devices without physical access | Sync, restart, lock, passcode reset, retire, wipe, Autopilot reset (`Devices > All devices`) |
| **Apps Management** | Deploying, updating & removing apps | Win32, MSI, Store, M365 Apps, iOS/Android apps (`Apps > All apps`) |
| **Patch Management** | Keeping OS & software up to date | WUfB rings, feature/quality update policies, driver updates (`Devices > Windows updates`) |
| **Access Management** | Controlling access to resources | Conditional Access with device compliance (`Entra admin center`) |
| **Reporting** | Visibility into fleet health & status | Intune reports, Endpoint Analytics, Log Analytics (`Reports`) |
| **Assets Management** | Inventory of devices & details | Hardware inventory, OS version, ownership, primary user (`Devices > All devices`) |
| **Audit** | Tracking admin actions & changes | Audit logs (`Tenant administration > Audit logs`) |

---

**Next:** [Module 5: Architecture, Platforms, Prerequisites & Licensing →](./05-intune-architecture-platforms-licensing.md)
