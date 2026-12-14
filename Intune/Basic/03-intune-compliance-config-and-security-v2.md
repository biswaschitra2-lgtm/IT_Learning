# Module 3: Compliance, Configuration & Security

> **Series:** Microsoft Intune Device Management Essentials (3 of 5) — *Pillars 3 & 4*
> **Navigation:** [← Module 2](./02-intune-asset-management-and-deployment-v2.md) | [Index](./00-intune-modules-README-v2.md) | [Next: Module 4 — Lifecycles & Admin Map →](./04-intune-lifecycles-and-admin-map.md)

![Compliance (Evaluate Only) vs. Configuration (Enforce & Remediate) + Security](./intune_compliance_vs_config.png)

```mermaid
flowchart LR
    subgraph P3["Pillar 3: Compliance vs. Configuration"]
        direction TB
        Comp["Compliance Settings\n(Evaluate & Report Only)"] --> Status["Compliant / Non-Compliant\n(Does NOT Fix Gaps)"]
        Config["Configuration Profiles\n(Enforce & Remediate)"] --> Fix["Actively Fixes Gaps\n(e.g., Force Password Reset, Sleep Time)"]
        Extras["Extensions & Transition"] --> PS["PowerShell Scripts\n(Non-Native Settings)"]
        Extras --> CoMgmt["Co-Management\n(SCCM + Intune: 7 Workloads)"]
        Extras --> EA["Endpoint Analytics (XMO)\n(Boot Delays & App Crashes)"]
    end

    subgraph P4["Pillar 4: Security & Governance"]
        direction TB
        RBAC["RBAC\n(Read-Only vs. Read/Write)"]
        Rep["Reporting\n(Deployment Outcomes)"]
        Mon["Monitoring\n(Device Health & Licenses)"]
    end
```

---

> [!IMPORTANT]
> **Key Interview Distinction — Compliance vs. Configuration:**
> - **Compliance Settings** *evaluate and report* devices against a baseline (e.g., Windows 11 or minimum 6-character password) and classify them as **Compliant** or **Non-Compliant**. They **do not fix** gaps on their own.
> - **Configuration Management (Profiles)** *actively enforce and remediate*—such as configuring sleep time or wallpaper, or forcing users with shorter passwords to reset them to at least 6 characters.

---

## Pillar 3: Additional Policy & Transition Tools

- **PowerShell Scripts:** Automates or configures settings not natively available in Intune out of the box—the go-to fallback when a default Intune option does not exist.
- **Co-Management:** A hybrid **transition bridge** where **SCCM and Intune** manage a device simultaneously, shifting **7 workloads** (such as Windows Update for Business patching) incrementally from SCCM to Intune until SCCM can be retired.
- **Endpoint Analytics (XMO):** A reporting and recommendation engine aligned with **Experience Management (XMO)** that diagnoses performance issues—such as a 5-minute vs. 2-minute boot delay or repeated Microsoft Teams crashes—and recommends fixes (app upgrades, battery/SSD replacements, or resolving policy conflicts).

---

## Pillar 4: Security, Reporting & Monitoring

- **Role-Based Access Control (RBAC):** Defines administrative tasks and permissions—such as **Read-only** (view console data) vs. **Read/Write** (create, edit, or delete policies)—and isolates duties across Intune, Entra ID, SharePoint, OneDrive, and Defender teams.
- **Reporting:** Tracks deployment outcomes (e.g., how many of 50 targeted machines succeeded or failed during a Google Chrome deployment).
- **Monitoring:** Provides continuous visibility into deployment status, **device health monitoring**, and **Intune license monitoring**.

---

**Next:** [Module 4: Device & App Lifecycles + Admin Center Map →](./04-intune-lifecycles-and-admin-map.md)
