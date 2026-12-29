# Device Enrollment (Self) & Enrollment Trace (Classes 6–7)

> **Series:** Microsoft Intune Device Management Essentials (Classes 6 & 7)
> **Sources:** `6. Device Enrollment (Self)-part1/2/3.mp4`, `7. Enrollment+Trace-part1/2/3.mp4`, and `CamScanner 29-12-2026 02.50.pdf`

---

## Table of Contents

- [1. Device Enrollment Fundamentals](#1-device-enrollment-fundamentals)
- [2. Intune Enrollment Methods & Two-Step Flow](#2-intune-enrollment-methods--two-step-flow)
- [3. Enrollment Status Check & Tracing (4 Methods)](#3-enrollment-status-check--tracing-4-methods)
- [4. Event Viewer Enrollment Trace (Event IDs 4–75)](#4-event-viewer-enrollment-trace-event-ids-475)
- [5. Content Accuracy & Corrections](#5-content-accuracy--corrections)

---

## 1. Device Enrollment Fundamentals

> [!NOTE]
> **Enrollment Is Mandatory for Management:** Microsoft Intune can manage a device **only after enrollment** (Stage 1 of the Device Lifecycle: `Enroll → Configure → Protect → Retire`). During enrollment, Intune installs a **management profile** on the device to deploy and enforce policies, apps, and certificates.

- **Dynamic Group Auto-Provisioning:** Once enrolled, a device matching a Dynamic Group rule (e.g., Windows OS) automatically joins that group and receives all assigned licenses, certificates, roles, applications, compliance policies, and configuration profiles.
- **Platform & Limit Restrictions:**
  - **Device Platform Restrictions** (`Devices > Windows > Onboarding / Enrollment > Device platform restrictions`): Enrollment is enabled for all supported platforms by default (**Windows, macOS, iOS/iPadOS, Android**, plus **Linux**; **tvOS** is not supported). Admins can block specific platforms or block **Personal** enrollment while allowing **Corporate** enrollment.
  - **Device Limit Restrictions:** Caps how many devices a user can enroll (e.g., 5 by default, 15 for IT). Once the limit is reached, the user must unenroll an unused device before enrolling a new one.
- **Ownership & Primary User Rule:** Intune determines whether a device is **Personal** or **Corporate** (and assigns the **Primary User**) strictly based on the **enrollment method used**, not who physically purchased the laptop.

---

## 2. Intune Enrollment Methods & Two-Step Flow

```mermaid
flowchart LR
    User["User Enters Work/School Credentials"] --> Entra["Microsoft Entra ID<br/>(Verify Credentials + MFA)"]
    Entra -->|"Register (Personal) or Join (Corporate)"| Scope{"MDM User Scope<br/>(All / Some / None)"}
    Scope -->|"Enabled for User"| Intune["Auto-Enroll in Microsoft Intune<br/>(Install Management Profile)"]
    Scope -->|"None or Excluded from 'Some'"| EntraOnly["Entra ID Only<br/>(No Auto-Enrollment in Intune)"]
    EntraOnly -->|"Manual Fallback"| MDMOnly["MDM-Only Enrollment<br/>(Re-enter Credentials)"]
```

### User-Initiated (Self-Enrollment) via `Settings > Accounts > Access work or school`

| UI Option | Enrollment Method | Entra Join Type | Intune Ownership | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`Connect`** | **BYOD** (Bring Your Own Device) | **Entra Registered** | **Personal** | Common for personal laptops/mobiles accessing corporate apps |
| **`Enroll only in device management`** | **MDM-Only Enrollment** | *N/A (MDM Join)* | **Personal / MDM** | Used when auto-enrollment is off or device is already Entra-registered |
| **`Join this device to Microsoft Entra ID`** | **Entra ID Join** | **Entra Joined** | **Corporate** | Full corporate cloud join |
| *OOBE Zero-Touch* | **Windows Autopilot** | **Entra Joined / Hybrid** | **Corporate** | Covered as a dedicated multi-day topic |

### Admin-Initiated Enrollment
Admins can configure policies (e.g., **GPO**, **SCCM Co-Management**, or bulk provisioning) to force automatic enrollment without user involvement.

> [!IMPORTANT]
> **One-Method-Per-Device Rule:** On a Windows device under `Access work or school`, once you enroll using one of the three self-enrollment options (BYOD, MDM-Only, or Entra Join), you cannot simultaneously use the other two methods on the same device without disconnecting or resetting.

---

## 3. Enrollment Status Check & Tracing (4 Methods)

### 1. Synchronization (`Settings > Accounts > Access work or school > Info > Sync`)
- Verifies that the **Info** button is present, displays applied management areas/policies, and allows triggering a manual **Sync** (or viewing sync error codes if policy check-in fails).

### 2. Windows Registry (`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Enrollments`)
- Navigate to `HKLM\SOFTWARE\Microsoft\Enrollments` and `EnterpriseResourceManager\Tracked` to inspect tracked enrollment GUIDs.
- **MMPC Note:** A device may first show an entry for **MMPC** (*Microsoft Managed Public Cloud*) alongside the Intune enrollment GUID. Compare the tracked GUIDs to locate the linked Intune entry containing **`TenantID`** (Directory ID), **`UPN`** (the enrolling user account), **`ProviderID`**, and certificate thumbprints.
- **Lab Caution:** Deleting the active enrollment GUID key immediately removes the `Info` button. Never export/import enrollment registry keys from one machine to another because certificate thumbprints are unique per device.

### 3. Command Prompt (`dsregcmd /status`)
- Run **`dsregcmd /status`** (*Device Registration Command*) in CMD or PowerShell to inspect:
  - **Device State:** `AzureAdJoined`, `EnterpriseJoined`, `DomainJoined`
  - **Device Details & Tenant Details:** Join type, Tenant ID, and MDM URLs
  - Particularly valuable when troubleshooting **Hybrid Entra Join** devices.

### 4. Event Viewer (`DeviceManagement-Enterprise-Diagnostics-Provider`)
- **Path:** `Applications and Services Logs > Microsoft > Windows > DeviceManagement-Enterprise-Diagnostics-Provider > Admin` *(or `Operational` / `Enrollment` depending on Windows build)*.
- **95–99% of Intune enrollment and policy troubleshooting starts in this log.**

---

## 4. Event Viewer Enrollment Trace (Event IDs 4–75)

```mermaid
flowchart LR
    E4["ID 4<br/>Cert Policy Request Sent"] --> E6["ID 6<br/>Cert Policy Response Processed"]
    E6 --> E8["ID 8<br/>Cert Enrollment Request Sent"]
    E8 --> E10["ID 10<br/>Cert Enrollment Response Parsed"]
    E10 --> E16["ID 16<br/>OMA-DM Client Configured"]
    E16 --> E58["ID 58<br/>Provisioning Succeeded"]
    E58 --> E72["ID 72<br/>MDM Enrollment Succeeded"]
    E72 -.->|"GPO / SCCM Co-Mgmt Only"| E75["ID 75<br/>Special Case Event"]
```

| Event ID | Meaning in Event Viewer | What Happens Behind the Scenes |
| :---: | :--- | :--- |
| **`4`** | Certificate Policy request sent successfully | Device asks the server which certificate and security settings to trust |
| **`6`** | Certificate Policy response processed successfully | Server processes the request and returns policy instructions |
| **`8`** | Certificate Enrollment request sent successfully | Device requests its enrollment certificate |
| **`10`** | Certificate enrollment response parsed successfully | Certificate is generated locally and parsed |
| **`16`** | **OMA-DM** client configuration succeeded | Establishes the built-in *Open Mobile Alliance Device Management* channel with Intune |
| **`58`** | Provisioning succeeded | Configuration provisioning completes |
| **`72`** | **Enroll Succeeded** (Manual / Self-Join) | Intune enrollment is complete; device can now sync policies |
| **`75`** | *Special Case Enrollment* | Generated when enrollment is triggered via **GPO** or **SCCM Co-Management** |

---

## 5. Content Accuracy & Corrections

> [!WARNING]
> **Verified Corrections Against Class Recordings & Windows Tooling:**
> 1. **CMD Command (`dsregcmd /status`):** The handwritten notes show `dsregcmd /ent status`. The valid Windows command is **`dsregcmd /status`**.
> 2. **Event ID `16` vs. `36`:** The top summary in the handwritten notes lists `[4, 6, 8, 10, 36, 58, 72]`, where `36` is a transcription typo. The **correct Event ID is `16`** (*OMA-DM client configuration succeeded*), which matches both the lower-right section of the same handwritten page and the recorded lecture (`4, 6, 8, 10, 16, 58, 72`, plus `75` for GPO/SCCM).
