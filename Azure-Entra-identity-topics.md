# A) Hybrid identity (on-prem AD → cloud) — synchronization & device identity

**1) Directory hygiene (pre-sync)**

* **What/Why:** Fix duplicates/formatting so sync is predictable.
* **Setup basics:** Run **IdFix** against your on-prem AD; remediate errors (duplicates, malformed UPNs, illegal characters).
* **Troubleshooting tools:** **IdFix**, **Entra Connect Health** (Sync), **Entra Admin Center → Users** (source of authority), **Event Viewer** on the sync server, **miisclient.exe** (Synchronization Service Manager).

**2) Microsoft Entra Connect Sync (agent-based, classic “AD Connect”)**

* **What/Why:** Full, stateful directory synchronization from AD to Entra ID (users, groups, contacts; optional writeback).
* **Setup basics:** Install on a domain-joined Windows Server; select **Password Hash Sync (PHS)** by default; configure UPN suffixes, OU filtering, attribute filtering as needed; verify initial sync; enable **password writeback** if using SSPR.
* **Troubleshooting tools:** **Synchronization Service Manager (miisclient.exe)**, **Entra Connect Health**, **Provisioning logs** (Entra), **Azure Monitor/Log Analytics** (ProvisioningLogs table).

**3) Microsoft Entra Connect Cloud Sync (lightweight agents)**

* **What/Why:** Cloud-managed sync using multiple lightweight agents; good for multi-forest and minimal footprint.
* **Setup basics:** Install **Cloud Sync provisioning agent** on one or more domain-joined servers; create cloud sync configuration in Entra; map scoping filters and attribute flows; enable high availability by adding extra agents.
* **Troubleshooting tools:** **Entra Admin Center → Identity → Lifecycle → Cloud Sync**, **Provisioning logs**, **Agent status blade**, **Connect Health** (if enabled).

**4) Password Hash Synchronization (PHS)**

* **What/Why:** Hash-of-hash sync for cloud sign-in with high availability and minimal dependencies.
* **Setup basics:** Enable during Connect setup; ensure outbound 443; confirm “**Password hash sync**” and “**Seamless SSO**” states in Entra.
* **Troubleshooting tools:** **Sign-in logs** (look for **Authentication requirement: Password**), **Connect Health** (Sync), **Provisioning logs** for password events.

**5) Pass-Through Authentication (PTA)**

* **What/Why:** Validates passwords on-prem via PTA agents; useful for strict password policy or non-reversible hash rules.
* **Setup basics:** Install **PTA agent** on 2+ domain-joined servers; optionally enable **Seamless SSO**; keep 443 outbound open; verify agent health.
* **Troubleshooting tools:** **PTA agent status** in Entra; **Sign-in logs** (Auth requirement: **PTA**); **Connect Health (Auth)**.

**6) Seamless Single Sign-On (Seamless SSO)**

* **What/Why:** Silent SSO from domain-joined, intranet-connected devices to Entra when using PHS/PTA.
* **Setup basics:** Enable in Connect; SPNs and computer account (AZUREADSSOACC) are created; ensure browsers allow Integrated Auth to tenant URLs; intranet zone/GPO tuned.
* **Troubleshooting tools:** **Sign-in logs** (Kerberos SSO), **AZUREADSSOACC** computer account checks, browser/zone diagnostics.

**7) Federation with AD FS (legacy/exception)**

* **What/Why:** WS-Federation/SAML with on-prem IdP; now primarily for edge cases (complex 3rd-party MFA flows, unique auth claims).
* **Setup basics:** Build AD FS farm + WAP; establish Entra relying-party trust; manage certificates (service token, SSL); plan migration path off AD FS where feasible.
* **Troubleshooting tools:** **AD FS Admin logs**, **WAP logs**, **Sign-in logs** (federated), **Connect Health for AD FS**.

**8) Hybrid Azure AD Join (HAADJ)**

* **What/Why:** Devices remain AD-joined but also register in Entra; enables device-based Conditional Access.
* **Setup basics:** Configure SCP (service connection point) via Connect wizard or GPO; meet device OS prerequisites; allow device registration; verify in **dsregcmd /status**.
* **Troubleshooting tools:** **dsregcmd /status**, **Device Registration** event logs, **Entra Devices** blade, **Conditional Access → Insights**.

**9) Writeback features**

* **What/Why:** Cloud → on-prem flows (e.g., **password writeback** for SSPR; **group writeback v2** for M365 groups).
* **Setup basics:** Enable during Connect configuration; ensure permissions in AD; confirm writeback scope.
* **Troubleshooting tools:** **Provisioning logs**, **miisclient.exe** run history, **Connect Health**.

---

# B) “On-prem authentication to cloud” patterns (auth happens on/with on-prem components)

**10) PTA + Seamless SSO (see above)**

* **Use when:** You want on-prem validation without federation complexity.
* **Setup/Troubleshooting:** As in (5) and (6).

**11) Federation via AD FS (see above)**

* **Use when:** Strict compliance/claims or legacy protocols mandate it.

**12) Certificate-Based Authentication to Entra (CBA)**

* **What/Why:** X.509 client-cert auth to Entra; leverages your on-prem PKI.
* **Setup basics:** Publish trusted CA chains to Entra; define CBA policies and mappings; ensure client cert enrollment & key storage (TPM/smartcard).
* **Troubleshooting tools:** **Sign-in logs** (Client certificate), **Authentication methods** reports, **PKI/CA logs**.

**13) Windows Hello for Business (Hybrid)**

* **What/Why:** Phishing-resistant auth for AD + Entra (key trust or cert trust).
* **Setup basics:** Choose **hybrid key trust** (simpler) or **cert trust**; configure GPO/Intune policies; verify DC/ADFS requirements if using cert trust.
* **Troubleshooting tools:** **dsregcmd**, **User Device Registration** logs, **WHfB operational** logs, **Sign-in logs** (hello for business).

**14) NPS Extension for Microsoft Entra MFA (RADIUS)**

* **What/Why:** Add Entra MFA to VPN/Wi-Fi/RADIUS via NPS.
* **Setup basics:** Install **NPS Extension** on your NPS; register app in Entra; ensure time/NTLM policies; test PAP/CHAP/EAP flows per vendor.
* **Troubleshooting tools:** **NPS logs**, **Event Viewer (NPS Extension)**, **MFA usage** reports.

**15) Microsoft Entra Domain Services (managed domain)**

* **What/Why:** Managed domain in Azure for NTLM/Kerberos/LDAP apps without running AD DS VMs.
* **Setup basics:** Create managed domain; link virtual network; sync from Entra; join VMs/apps to the managed domain.
* **Troubleshooting tools:** **AAD DS Health** blade, **sign-in and audit logs** (service), **VM logs** for domain join.

---

# C) Cloud-only identity (no on-prem AD)

**16) Cloud-only users & groups**

* **What/Why:** Identities originate and live in Entra only.
* **Setup basics:** Create users/groups in Entra (or via Graph/PowerShell); enforce naming/UPN conventions.
* **Troubleshooting tools:** **Audit logs**, **Access reviews** (if P2), **Group membership** reports.

**17) Strong authentication methods**

* **What/Why:** MFA with **Microsoft Authenticator**, **FIDO2 security keys**, **Windows Hello for Business (cloud)**, **Temporary Access Pass (TAP)**, and **CBA**.
* **Setup basics:** Define allowed methods under **Authentication methods**; require via **Conditional Access** or **Security defaults**; distribute onboarding instructions.
* **Troubleshooting tools:** **Authentication methods activity**, **Sign-in logs** (requirement & result), **Registration details** per user.

**18) Conditional Access (CA)**

* **What/Why:** Policy engine (user/app/risk/device/location) to enforce MFA, device compliance, session controls.
* **Setup basics:** Start with **report-only**, validate **What-If**; roll out hardened policies (block legacy auth, require MFA, require compliant device).
* **Troubleshooting tools:** **CA insights & reporting**, **Sign-in logs → Conditional Access** tab, **What-If** tool, **Log Analytics** (SigninLogs).

**19) Identity Protection (risk-based)**

* **What/Why:** Automated user/sign-in risk detection driving policies (require password reset, block).
* **Setup basics:** Enable user & sign-in risk policies; tune exclusions; monitor risky users/sign-ins.
* **Troubleshooting tools:** **Risky users**, **Risk detections**, **Sign-in logs** (risk), **Workbooks**.

**20) Privileged Identity Management (PIM)**

* **What/Why:** Just-in-time/admin time-bound elevation, approvals, access reviews.
* **Setup basics:** Onboard Azure RBAC and Entra roles to PIM; define assignment rules, approvals, MFA/justification; enable alerts.
* **Troubleshooting tools:** **PIM audit history**, **Access reviews**, **Audit logs**.

**21) Device identity (cloud-only)**

* **What/Why:** **Azure AD Join** with **Intune** MDM/MAM for compliance and CA.
* **Setup basics:** Autopilot enrollment; device compliance policies; app protection; baseline security hardening.
* **Troubleshooting tools:** **Intune device reports**, **Device compliance** state, **dsregcmd** on the device.

**22) App integration & SSO**

* **What/Why:** **Enterprise Apps** (SAML/OIDC/WS-Fed) and **App registrations** (Graph API, custom apps).
* **Setup basics:** Choose protocol; configure reply URLs/redirect URIs; upload SAML metadata if applicable; assign users/groups; (optional) **SCIM provisioning**.
* **Troubleshooting tools:** **Sign-in logs (application)**, **App provisioning logs**, **Token diagnostics** (JWT claims), **Graph Explorer**.

**23) External Identities (B2B) & Cross-tenant sync**

* **What/Why:** Collaborate with partners; automatically provision and govern guest users.
* **Setup basics:** Configure **cross-tenant access settings**; invite or sync guests; apply CA/MFA; (optional) **SCIM** for SaaS targets.
* **Troubleshooting tools:** **External identities** audit/provisioning logs, **Access reviews**, **Sign-in logs** (guest).

**24) Lifecycle provisioning (HR-driven & SaaS)**

* **What/Why:** Automate joiner-mover-leaver; SCIM to apps; Workday/SuccessFactors inbound.
* **Setup basics:** Configure HR connector (cloud) or on-prem provisioning agents; define attribute mappings; pilot → enforce.
* **Troubleshooting tools:** **Provisioning logs**, **Agent health**, **Workbooks**.

**25) Managed identities (for Azure resources)**

* **What/Why:** Service principal identities managed by Azure; no secrets.
* **Setup basics:** Enable system-assigned/user-assigned MI; grant least-privileged roles; swap app secrets for MI auth.
* **Troubleshooting tools:** **Azure Activity/Audit logs**, **ManagedIdentitySignInLogs** (if collected), **Access denied** traces in resource logs.

---

# D) Standard Microsoft troubleshooting tools & where to use them

* **Microsoft Entra Admin Center**

  * **Sign-in logs** (interactive & non-interactive), **Audit logs**, **Provisioning logs**, **Conditional Access insights**, **Authentication methods** activity, **Identity Protection** (risk).
* **Microsoft Entra Connect Health**

  * Health for **Sync**, **PTA**, **AD FS**: agent status, alerts, latency, error drill-downs.
* **Synchronization Service Manager (miisclient.exe)**

  * For **Connect Sync** run profiles, connector space/object flow errors, export/import deltas.
* **IdFix**

  * Pre-sync cleanup for AD; repeat during lifecycle to maintain hygiene.
* **Azure Monitor / Log Analytics**

  * Centralize logs: **SigninLogs**, **AuditLogs**, **ProvisioningLogs**, **AADManagedIdentitySignInLogs**; build KQL workbooks/alerts.
* **Intune (Endpoint Manager)**

  * Device join/compliance state, enrollment failures, policy/reporting.
* **Graph Explorer / Microsoft Graph PowerShell**

  * Inspect/repair directory objects, service principals, app registrations; verify attributes/assignments.
* **AD FS & NPS event logs (when used)**

  * Federation and RADIUS/MFA extension diagnostics.
* **Device-side tools**

  * **dsregcmd /status** (join/registration), browser/devtools for OIDC redirects, Windows Event Viewer (User Device Registration, AAD).

---

## Quick licensing pointers (choose features accordingly)

* **P1** commonly needed for **Conditional Access**, **Hybrid Azure AD Join insights**, **SSPR with writeback**, many **provisioning** scenarios.
* **P2** required for **Identity Protection** and **PIM**.

---

## Minimal “first-run” checklists (by approach)

* **Cloud-only (greenfield)**

  1. Create users/groups in Entra; set UPN domain.
  2. Enable **MFA** methods; deploy **CA** (report-only → enforce).
  3. Join devices to **Azure AD**; enroll in **Intune**; set compliance policies.
  4. Integrate apps (SAML/OIDC); assign access; (optional) SCIM.

* **Hybrid with PHS + Seamless SSO (recommended default)**

  1. Clean AD with **IdFix**; add verified domain in Entra.
  2. Install **Entra Connect Sync**; select **PHS** (+ **Seamless SSO**).
  3. Configure **OU/attribute filters**; run initial sync; validate identities.
  4. Enable **SSPR (password writeback)**; pilot **CA** policies.
  5. (Optional) Configure **Hybrid Join**; verify with **dsregcmd**.

* **Hybrid with PTA (passwords validated on-prem)**

  1. Same as above, but select **PTA**; deploy 2+ **PTA agents**.
  2. Enable **Seamless SSO**; verify agent health in Connect Health.
  3. Proceed with SSPR/CA as above.

* **Federation (only if required)**

  1. Build **AD FS** farm + **WAP**; configure RPT to Entra.
  2. Monitor via **Connect Health for AD FS**; plan future defederation.


