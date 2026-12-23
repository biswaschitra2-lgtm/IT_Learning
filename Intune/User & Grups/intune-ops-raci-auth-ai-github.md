# Intune Operations, RACI Boundaries, Authentication & Agentic AI (Class 3)

> **Series:** Microsoft Intune Device Management Essentials — *Class 3*  
> **Sources Covered:** `3.General DIscussion-part1.mp4`, `3.General DIscussion-part2.mp4`, `3.General DIscussion-part3.mp4`, and `CamScanner 24-12-2026 00.32.pdf`

![Intune Operations, RACI Boundaries, Auth & Agentic AI Workflow](./intune_ops_raci_ai_workflow.png)

---

## Table of Contents

- [1. Virtual Lab Setup & Cloud vs. On-Premises Recap](#1-virtual-lab-setup--cloud-vs-on-premises-recap)
- [2. Authentication vs. Authorization](#2-authentication-vs-authorization)
- [3. Operational Boundaries: VPN, Certificates & RACI Matrix](#3-operational-boundaries-vpn-certificates--raci-matrix)
- [4. Agentic AI & the Future of Endpoint Operations](#4-agentic-ai--the-future-of-endpoint-operations)
- [5. Portals & Next Step](#5-portals--next-step)

---

## 1. Virtual Lab Setup & Cloud vs. On-Premises Recap

- **Lab Preparation:** Download the 64-bit **Windows 11 Enterprise Evaluation ISO** (`25H2` / `26X2`, ~6–8 GB), enable **Hyper-V**, and build a local virtual machine for Intune enrollment testing.
- **Cloud ("Pay & Consume") vs. On-Premises ("Build from Scratch"):**
  - **On-Premises (SCCM):** Requires physical data centers/servers, **VPN** tunnels, costly antivirus/infrastructure, and restricts access to company-issued devices.
  - **Cloud (Microsoft Intune):** SaaS model—purchase licenses and start managing immediately with **no VPN** and **no on-prem servers**, supporting Windows, macOS, Linux, and personal/BYOD devices once registered in **Microsoft Entra ID**.

---

## 2. Authentication vs. Authorization

```mermaid
flowchart LR
    User["User Sign-In"] --> AuthN["Authentication<br/>(Who are you?)"]
    AuthN --> Directory["On-Prem: Active Directory<br/>Cloud: Microsoft Entra ID"]
    Directory --> AuthZ["Authorization<br/>(What can you access?)"]
    AuthZ --> CA["Permissions & Conditional Access<br/>(Parent vs. Subsidiary Scope)"]
```

| Concept | What It Verifies | Where It Happens |
| :--- | :--- | :--- |
| **Authentication** | **Who you are** (username/password sign-in) | **Active Directory** (on-prem) or **Microsoft Entra ID** (cloud) |
| **Authorization** | **What resources you are allowed to access** based on permission level and **Conditional Access** | Resource & policy layer (e.g., signing into a parent corporate domain does not automatically grant access to every subsidiary's resources) |

---

## 3. Operational Boundaries: VPN, Certificates & RACI Matrix

### VPN & NDES / RADIUS Boundaries

```mermaid
flowchart LR
    subgraph NetAD["Network & AD Teams"]
        N1["Backend VPN Infrastructure"]
        N2["RADIUS Servers"]
        N3["NDES / CA Servers"]
    end

    subgraph IntuneTeam["Intune Admin Scope"]
        I1["Deploy VPN Agent App"]
        I2["Deploy Per-Device / Per-User Certificates"]
        I3["Verify Subject Name, Template & Connectors"]
    end

    NetAD <-->|RACI Boundary| IntuneTeam
```

- **Network / AD Team Scope:** Backend VPN infrastructure, **RADIUS servers**, and **NDES / CA servers** are owned by the **Network / AD teams**—not the Intune team.
- **Intune Admin Scope:** Deploy the **VPN agent application** and **per-device or per-user authentication certificates** (tracked by **Subject Name** and certificate template, and verified via Intune **Connectors** for last contact and failures).

### RACI Matrix & Scope Discipline

> [!IMPORTANT]
> **RACI vs. KRA & KPI:** **KRA** (Key Responsibility Area) and **KPI** (Key Performance Indicator) measure performance *within* a single team, whereas **RACI** (**R**esponsible, **A**ccountable, **C**onsulted, **I**nformed) clarifies ownership *across multiple teams* so production incidents (such as Always-On VPN outages) do not turn into blame games.

- **App Deployment Example:** Intune is **Responsible** for deploying the app, while the **Customer/Client** is **Responsible** for providing installation binaries/setup files and approving license costs.
- **SOW / Scope Discipline:** Not all 50+ Intune features are included in every contract; out-of-scope requests must be evaluated and scoped separately.

---

## 4. Agentic AI & the Future of Endpoint Operations

- **Current Enterprise Adoption:** Organizations currently use **query-based AI agents / chatbots** (e.g., retrieving a machine's BitLocker recovery key or querying total Intune device inventory via **Copilot Studio**, **MCP servers**, and **Power Automate**). Fully automated production changes (such as app deployments or patching) remain limited due to model errors and hallucinations.
- **Projected 5–10 Year Shift (70 / 30 Model):** IT operations are expected to move toward **~70% Agentic AI** (dedicated virtual agents for Intune, Entra ID, and ServiceNow coordinating tasks) and **~30% humans** focused on oversight, governance, and complex engineering.
- **Career Takeaway:** Building small, practical **AI agents / bots** (e.g., Intune inventory or BitLocker lookup bots) and adding them to your resume helps differentiate your profile amid industry restructuring.

---

## 5. Portals & Next Step

- **Intune Admin Portals:** [`intune.microsoft.com`](https://intune.microsoft.com/) | Shortcut: `aka.ms/in`
- **Upcoming Topic:** **Device Enrollment (Self)** — Connecting and enrolling devices into Microsoft Intune.

> [!TIP]
> Keep `intune_ops_raci_ai_workflow.png` in the same GitHub folder as this `.md` file so the embedded infographic renders automatically alongside the Mermaid diagrams.
