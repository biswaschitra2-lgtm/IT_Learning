# Microsoft Intune Essentials — Short Notes (Illustrated)

> **Cloud UEM (SaaS on Azure)** | **Focus:** MDM + MAM (WIP) | **Identity:** Microsoft Entra ID | **Cert:** `MD-102`

## 1. Why Cloud (Intune) vs. On-Premises (SCCM)

![Cloud Management (Microsoft Intune) vs. On-Premises (SCCM)](./intune_cloud_vs_onprem.png)

- **Primary Goal:** Protect **corporate data** (more valuable than the physical hardware).
- **Cloud Advantage:** No on-prem servers, AC, or maintenance; **no VPN needed** for remote devices; supports **corporate + BYOD**; subscription-based SaaS.

---

## 2. The Four Pillars

![Overview of Microsoft Intune Four Pillars](./intune_four_pillars.png)

1. **Asset Management:** Hardware/software inventory (RAM, BitLocker, installed apps) to patch **vulnerabilities**, remove **unapproved apps** (e.g., WhatsApp), and plan hardware upgrades. Includes **Remote Help** (**attended** via security code; **unattended** via RDP).
2. **Deployment & Co-Management:** Self-service apps via **Company Portal**.
   - **App & Store Deployment:** Win32, MSI, M365, Store, iOS/Android (`Apps > All apps`).
   - **Patching & Updates:** Monthly Windows patches (**2nd Tuesday**; check via `winver`), **Feature Updates** (e.g., Win 10 → Win 11), and **Autopatch** (automated).
   - **Windows Autopilot:** Zero-touch provisioning—vendors ship directly to users; sign-in auto-installs policies & apps.

![Compliance vs. Configuration & Security Tools](./intune_compliance_vs_config.png)

3. **Compliance & Configuration:**
   - **Compliance Policies:** *Evaluate & report* only (**Compliant** vs. **Non-Compliant**; e.g., Win 11, 6-char password). **Does not fix.**
   - **Configuration Profiles:** *Enforce & remediate* (e.g., sleep time, wallpaper, force password reset).
   - **Extras:** **PowerShell Scripts** (for non-native settings), **Co-Management** (SCCM + Intune sharing **7 workloads** as a transition bridge), **Endpoint Analytics** (XMO—diagnoses slow boots/crashes).
4. **Security:** **RBAC** (Read-only vs. Read/Write; separates Intune, Entra ID, SharePoint, Defender duties), **Reporting**, and **Monitoring** (device health & licenses).

---

## 3. Lifecycles

![MDM Device and App Lifecycles](./intune_lifecycles.png)

- **MDM Device Lifecycle:** `1. Enroll` (Autopilot/ADE/Android Enterprise/BYOD) → `2. Configure` (profiles) → `3. Protect` (MFA, Windows Hello) → `4. Retire` (remove org access).
- **App Lifecycle:** `1. Add` → `2. Deploy` → `3. Configure` → `4. Protect` (Conditional Access + MAM **selective wipe** of org data only) → `5. Retire`.

---

## 4. Key Portals & Admin Center Map
- **Portals:** `intune.microsoft.com` | `entra.microsoft.com` | `admin.microsoft.com`

| Task | Intune Location / Feature |
| :--- | :--- |
| **Enroll & Configure** | `Devices > Enrollment` / `Devices > Configuration` (Settings Catalog) |
| **Remote Actions & Inventory** | `Devices > All devices` (Sync, restart, lock, retire, wipe, hardware/OS) |
| **Apps & Updates** | `Apps > All apps` / `Devices > Windows updates` (WUfB rings) |
| **Security & Access** | `Endpoint security` (Baselines, Defender) / `Entra admin center` (Conditional Access) |
| **Reports & Audit** | `Reports` (Endpoint Analytics) / `Tenant administration > Audit logs` |

---

## 5. Architecture, Platforms, Prerequisites & Licensing

![Microsoft Intune Cloud Architecture & Ecosystem](./intune_architecture_ecosystem.png)

- **Platforms:** Windows (10/11), macOS, iOS, Android *(Linux & Windows Server in Defender/MDM architecture; **no tvOS**)*.
- **Browsers:** Edge, Safari (Mac), Chrome, Firefox.
- **Prerequisites:** EMS/Intune + M365 license, **MDM/MAM (WIP) user scope** (`Devices | Enrollment`), **Apple APNs Certificate** (Apple), **Entra ID Connect + ODJ Connector** (hybrid).
- **Licensing (Annual, INR/user/mo + GST):** **Plan 1** (₹665 — included in M365 E3/E5/F1/F3/Business Premium, EMS E3/E5, G3/G5, Education) | **Plan 2** (₹335 add-on) | **Intune Suite** (₹830 add-on — includes Plan 2, Remote Help, EPM, advanced analytics).
