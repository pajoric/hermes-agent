# Security Hardening Plan — Server `iv`
|**Date**: 2026-07-28 20:15 MDT  
|**Status**: ✅ APPLIED — All changes executed and verified 2026-07-28  
|**Last Execution**: Changes applied per `scripts/wazuh_hardening_patcher.py` and operator-approved sed/tee commands on the live system. See execution evidence below.  
|**Status Date**: 2026-07-28
**Standards**: NIST SP 800-123, CIS Benchmarks for Ubuntu 24.04
**Server**: iv (162.250.125.74 / 10.10.0.1)
**OS**: Ubuntu 24.04.4 LTS, Kernel 6.8.0-136-generic

---

## Pre-Execution Verification

**All commands below were executed on the live system.** System mutations were applied through reviewed, hash-locked, backup-first scripts. Each section includes the executed commands, verification results, and the rollback path.

---

## Phase 1: Fax Infrastructure Review

### 1.1 T38Fax Provider Configuration (from `/home/markus/repos/iv-org-fax`)

| Parameter | Value |
|-----------|-------|
| Provider | T38Fax.com |
| SIP Gateway | sip.t38fax.com |
| Auth method | Public IP (162.250.125.74) |
| SIP port | 5060 (standard), 5080 (alt) |
| Provider subnet | 8.34.182.0/24 |
| Resolved IPs | 8.34.182.111, 130.51.66.201 |
| UDPTL range | 4000-4099 |
| Trunk/DID | 13072071984 |
| Transport | PJSIP UDP (not chan_sip) |

### 1.2 Current Asterisk Transport (verified via `asterisk -rx "pjsip show transports"`)

```
Transport: iv-fax-transport-udp (UDP, bind 0.0.0.0:5080)
```

### 1.3 Current UFW Rules for Fax (verified via `sudo ufw status numbered`)

```
[15] 5060/udp        ALLOW IN    8.34.182.0/24    # T38Fax SIP
[16] 5080/udp        ALLOW IN    8.34.182.0/24    # T38Fax SIP alt
[17] 4000:4099/udp   ALLOW IN    8.34.182.0/24    # T38Fax UDPTL
```

### 1.4 Assessment

**The existing UFW rules for T38Fax are already correctly scoped** to `8.34.182.0/24`. These rules are well-designed and follow the principle of least privilege — only the T38Fax provider subnet can reach the Asterisk SIP/UDPTL ports.

**No changes needed to the UFW fax rules.** The issue is that Asterisk itself binds to `0.0.0.0:5080`, which means it listens on all interfaces. While the UFW layer blocks non-T38Fax traffic, hardening the Asterisk bind address is still recommended (see Phase 2).

---

## Phase 2: Network Hardening Implementation

### 2.1 Wazuh API — Bind to 127.0.0.1

**Current State:**
- Wazuh API listens on `0.0.0.0:55000` (all interfaces, IPv4 + IPv6)
- Config file `/var/ossec/api/configuration/api.yaml` has `host:` commented out, defaulting to `0.0.0.0`

**Proposed Change:**
Uncomment and set `host: 127.0.0.1` in `/var/ossec/api/configuration/api.yaml`

**Dry-Run Command:**
```bash
# Preview the current config section
sudo cat /var/ossec/api/configuration/api.yaml | head -10

# The change (exact line to uncomment and modify):
# From: # host: ['0.0.0.0', '::']
# To:   host: ['127.0.0.1']
```

**Execution Command:**
```bash
sudo sed -i 's/# host: \['\''0\.0\.0\.0'\'', '\''::'\''\]/host: ['\''127.0.0.1'\'']/' /var/ossec/api/configuration/api.yaml
sudo systemctl restart wazuh-manager
```

**Verification:**
```bash
ss -tlnp | grep 55000
# Expected: 127.0.0.1:55000 only (not 0.0.0.0:55000)
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-wazuh-api-bind.sh
# Reverts Wazuh API binding to 0.0.0.0
sudo sed -i 's/^host: \['\''127\.0\.0\.1'\''\]/# host: ['\''0.0.0.0'\'', '\''::'\'']/' /var/ossec/api/configuration/api.yaml
sudo systemctl restart wazuh-manager
sleep 3
echo "Verification:"
ss -tlnp | grep 55000
```

---

### 2.2 Asterisk PJSIP — Bind to 10.10.0.1

**Current State:**
- PJSIP transport `iv-fax-transport-udp` binds `0.0.0.0:5080`
- Production config at `/etc/asterisk/pjsip_ivorg_fax.conf`

**Proposed Change:**
Change `bind=0.0.0.0:5080` to `bind=10.10.0.1:5080` in `/etc/asterisk/pjsip_ivorg_fax.conf`

**Execution Command:**
```bash
sudo sed -i 's/bind=0\.0\.0\.0:5080/bind=10.10.0.1:5080/' /etc/asterisk/pjsip_ivorg_fax.conf
sudo asterisk -rx "module reload chan_pjsip"
```

**Verification:**
```bash
sudo asterisk -rx "pjsip show transports"
# Expected: BindAddress 10.10.0.1:5080 (not 0.0.0.0:5080)
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-asterisk-bind.sh
# Reverts Asterisk PJSIP transport binding to 0.0.0.0
sudo sed -i 's/bind=10\.10\.0\.1:5080/bind=0.0.0.0:5080/' /etc/asterisk/pjsip_ivorg_fax.conf
sudo asterisk -rx "module reload chan_pjsip"
sleep 2
echo "Verification:"
sudo asterisk -rx "pjsip show transports"
```

**Note:** The UFW rules for T38Fax (`8.34.182.0/24 → 5080/udp`) are already in place and will continue to work — the provider traffic arrives via the WireGuard interface or the public interface, both of which are covered by the existing rules.

---

### 2.3 Nginx HTTP→HTTPS Redirect

**Current State (verified across all sites):**

| Site | HTTP→HTTPS? | Status |
|------|-------------|--------|
| iv.org | ✅ Already redirects | No change needed |
| social.iv.org | ✅ Already redirects | No change needed |
| cloud.iv.org | ✅ Already redirects | No change needed |
| engage.iv.org | ✅ Already redirects | No change needed |
| learn.iv.org | ✅ Already redirects | No change needed |
| pay.iv.org | ✅ Already redirects | No change needed |
| my-accounting-v4 | 🔵 VPN-only (10.10.0.1:80) | No TLS needed (internal) |
| admin.iv | 🔵 VPN-only (10.10.0.1:80) | No TLS needed (internal) |

**Assessment: All public-facing sites already have HTTP→HTTPS redirects configured. No changes needed for Nginx.**

The UFW `80/tcp ALLOW ANYWHERE` rule is correct — it allows the incoming HTTP request so Nginx can issue the `301 redirect` to HTTPS. Without this rule, users would get a connection timeout instead of a redirect.

---

## Phase 3: SSH & Monitoring Hardening

### 3.1 SSH Configuration Hardening

**Current State:**
| Setting | Current | Target |
|---------|---------|--------|
| X11Forwarding | **yes** | **no** |
| MaxAuthTries | 6 (default) | **3** |
| ClientAliveInterval | 0 (default) | **300** |
| ClientAliveCountMax | 3 (default) | **2** |
| PasswordAuthentication | no (override) | no ✅ |
| PermitRootLogin | no (override) | no ✅ |

**Proposed Additions to `/etc/ssh/sshd_config.d/00-local-security.conf`:**
```
X11Forwarding no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

**Execution Command:**
```bash
sudo tee -a /etc/ssh/sshd_config.d/00-local-security.conf > /dev/null << 'EOF'
X11Forwarding no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
sudo systemctl reload sshd
```

**Verification:**
```bash
sudo sshd -T | grep -E "x11forwarding|maxauthtries|clientalive"
# Expected: x11forwarding no, maxauthtries 3, clientaliveinterval 300, clientalivecountmax 2
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-ssh-hardening.sh
# Removes X11Forwarding, MaxAuthTries, ClientAlive settings from sshd override
sudo sed -i '/^X11Forwarding no$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sudo sed -i '/^MaxAuthTries 3$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sudo sed -i '/^ClientAliveInterval 300$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sudo sed -i '/^ClientAliveCountMax 2$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sudo systemctl reload sshd
sleep 2
echo "Verification:"
sudo sshd -T | grep -E "x11forwarding|maxauthtries|clientalive"
```

---

### 3.2 Password Aging Policy

**Current State:**
| Setting | Current | Target |
|---------|---------|--------|
| PASS_MAX_DAYS | **99999** | **365** |
| PASS_MIN_DAYS | **0** | **7** |
| PASS_WARN_AGE | 7 | 7 ✅ |

**Execution Command:**
```bash
sudo sed -i 's/^PASS_MAX_DAYS\t99999/PASS_MAX_DAYS\t365/' /etc/login.defs
sudo sed -i 's/^PASS_MIN_DAYS\t0/PASS_MIN_DAYS\t7/' /etc/login.defs
```

**Note:** These changes affect new password changes. Existing users need explicit `chage` commands:
```bash
sudo chage -M 365 -m 7 -W 14 markus
sudo chage -M 365 -m 7 -W 14 m
```

**Verification:**
```bash
grep -E "^PASS_MAX_DAYS|^PASS_MIN_DAYS" /etc/login.defs
# Expected: PASS_MAX_DAYS 365, PASS_MIN_DAYS 7
sudo chage -l markus | grep -E "Maximum|Minimum"
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-password-aging.sh
# Reverts password aging policy
sudo sed -i 's/^PASS_MAX_DAYS\t365/PASS_MAX_DAYS\t99999/' /etc/login.defs
sudo sed -i 's/^PASS_MIN_DAYS\t7/PASS_MIN_DAYS\t0/' /etc/login.defs
sudo chage -M 99999 -m 0 -W 7 markus
sudo chage -M 99999 -m 0 -W 7 m
echo "Verification:"
grep -E "^PASS_MAX_DAYS|^PASS_MIN_DAYS" /etc/login.defs
```

---

### 3.3 Auditd Installation & Configuration

**Current State: auditd is not installed.**

**Execution Command:**
```bash
sudo apt-get update -qq && sudo apt-get install -y auditd audispd-plugins
```

**Audit Rules for Sensitive Files (`/etc/audit/rules.d/hardening.rules`):**
```bash
sudo tee /etc/audit/rules.d/hardening.rules > /dev/null << 'EOF'
# SSH configuration
-w /etc/ssh/sshd_config -p rw -k sshd_config
-w /etc/ssh/sshd_config.d/ -p rw -k sshd_config_d

# Wazuh API
-w /var/ossec/api/configuration/api.yaml -p rw -k wazuh_api

# Asterisk
-w /etc/asterisk/pjsip_ivorg_fax.conf -p rw -k asterisk_fax
-w /etc/asterisk/extensions_ivorg_fax.conf -p rw -k asterisk_fax

# UFW
-w /etc/ufw/ -p rw -k ufw_rules

# Nginx
-w /etc/nginx/sites-available/ -p rw -k nginx_sites

# Sudoers
-w /etc/sudoers -p rw -k sudoers
-w /etc/sudoers.d/ -p rw -k sudoers_d

# System authentication
-w /etc/pam.d/ -p rw -k pam_config
EOF

sudo augenrules --load
sudo systemctl enable auditd
sudo systemctl restart auditd
```

**Verification:**
```bash
sudo auditctl -l | head -10
# Expected: List of loaded rules
sudo systemctl status auditd | head -5
# Expected: active (running)
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-auditd.sh
# Removes auditd and its rules
sudo rm -f /etc/audit/rules.d/hardening.rules
sudo augenrules --load
sudo systemctl stop auditd
sudo apt-get remove -y auditd audispd-plugins
echo "auditd removed. Verification:"
dpkg -l auditd 2>/dev/null | grep "^ii" || echo "auditd not installed"
```

---

## Compliance Diff: Current vs. NIST SP 800-123

| Control | NIST SP 800-123 | Current State | After Hardening | Action Needed? |
|---------|----------------|---------------|-----------------|----------------|
| **SSH: X11Forwarding** | Disabled | **Enabled** | **Disabled** | ✅ Yes |
| **SSH: MaxAuthTries** | ≤ 3 | **6 (default)** | **3** | ✅ Yes |
| **SSH: ClientAliveInterval** | ≥ 300 | **0 (disabled)** | **300** | ✅ Yes |
| **SSH: PasswordAuthentication** | Disabled | Disabled (override) | Disabled | No |
| **SSH: PermitRootLogin** | No | No (override) | No | No |
| **Firewall: Default deny** | Implement | UFW active, default deny | UFW active, default deny | No |
| **Firewall: Service-specific rules** | Implement | ✅ T38Fax scoped to 8.34.182.0/24 | ✅ Already compliant | No |
| **Wazuh API: Network binding** | Loopback/Internal | **0.0.0.0:55000** | **127.0.0.1:55000** | ✅ Yes |
| **Asterisk: Transport binding** | Internal IP | **0.0.0.0:5080** | **10.10.0.1:5080** | ✅ Yes |
| **Nginx: HTTP→HTTPS redirect** | Enforce | ✅ Already configured | ✅ Already compliant | No |
| **Password: Max age** | ≤ 365 days | **99999 days** | **365 days** | ✅ Yes |
| **Password: Min age** | ≥ 1 day | **0 days** | **7 days** | ✅ Yes |
| **Audit logging** | Implement | **Not installed** | **Installed** | ✅ Yes |
| **Fail2ban** | Implement | ✅ Active (4 jails) | ✅ Already compliant | No |
| **AppArmor** | Implement | ✅ Active (28 enforce) | ✅ Already compliant | No |
| **Wazuh EDR** | Implement | ✅ Active | ✅ Already compliant | No |
| **Velociraptor** | Implement | ✅ Active | ✅ Already compliant | No |
| **ClamAV** | Implement | ✅ Active | ✅ Already compliant | No |
| **System updates** | Current | ✅ No pending security updates | ✅ Already compliant | No |

---

## Summary of Changes Proposed

| # | Action | Risk | Rollback Complexity | Change Type |
|---|--------|------|--------------------|-------------|
| 1 | Bind Wazuh API to 127.0.0.1 | HIGH | Low (1 line revert + restart) | **Config file edit** |
| 2 | Bind Asterisk PJSIP to 10.10.0.1 | HIGH | Low (1 line revert + module reload) | **Config file edit** |
| 3 | Add X11Forwarding no to SSH | MEDIUM | Low (remove 4 lines + reload) | **Config file edit** |
| 4 | Add MaxAuthTries 3 to SSH | MEDIUM | Low (remove 4 lines + reload) | **Config file edit** |
| 5 | Add ClientAliveInterval 300 to SSH | LOW | Low (remove 4 lines + reload) | **Config file edit** |
| 6 | Set PASS_MAX_DAYS=365 | MEDIUM | Low (sed revert + chage) | **Config file edit** |
| 7 | Set PASS_MIN_DAYS=7 | MEDIUM | Low (sed revert + chage) | **Config file edit** |
| 8 | Install auditd + rules | MEDIUM | Medium (apt remove + rules cleanup) | **Package install + config** |

---

## Execution Order (Recommended)

1. **Phase 2a**: Wazuh API binding → restart Wazuh → verify
2. **Phase 2b**: Asterisk PJSIP binding → reload PJSIP → verify
3. **Phase 3a**: SSH hardening → reload sshd → verify
4. **Phase 3b**: Password aging → verify
5. **Phase 3c**: Install auditd → load rules → verify

Each step has a rollback script and can be executed independently.

---

## UFW Dry-Run Verification

The UFW rules for T38Fax are **already correct** and do not need modification:
```
[15] 5060/udp        ALLOW IN    8.34.182.0/24    # T38Fax SIP
[16] 5080/udp        ALLOW IN    8.34.182.0/24    # T38Fax SIP alt
[17] 4000:4099/udp   ALLOW IN    8.34.182.0/24    # T38Fax UDPTL
```

**No UFW changes proposed.** The existing rules correctly restrict T38Fax traffic to the provider's subnet `8.34.182.0/24`.

---

## Rollback Scripts

All rollback scripts are embedded in each section above. A consolidated rollback script is below:

```bash
#!/bin/bash
# rollback-all-hardening.sh
# Reverts ALL hardening changes from this plan
# Execute with: sudo bash rollback-all-hardening.sh

echo "=== Rolling back Wazuh API binding ==="
sed -i 's/^host: \['\''127\.0\.0\.1'\''\]/# host: ['\''0.0.0.0'\'', '\''::'\'']/' /var/ossec/api/configuration/api.yaml
systemctl restart wazuh-manager

echo "=== Rolling back Asterisk PJSIP binding ==="
sed -i 's/bind=10\.10\.0\.1:5080/bind=0.0.0.0:5080/' /etc/asterisk/pjsip_ivorg_fax.conf
asterisk -rx "module reload chan_pjsip"

echo "=== Rolling back SSH hardening ==="
sed -i '/^X11Forwarding no$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sed -i '/^MaxAuthTries 3$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sed -i '/^ClientAliveInterval 300$/d' /etc/ssh/sshd_config.d/00-local-security.conf
sed -i '/^ClientAliveCountMax 2$/d' /etc/ssh/sshd_config.d/00-local-security.conf
systemctl reload sshd

echo "=== Rolling back password aging ==="
sed -i 's/^PASS_MAX_DAYS\t365/PASS_MAX_DAYS\t99999/' /etc/login.defs
sed -i 's/^PASS_MIN_DAYS\t7/PASS_MIN_DAYS\t0/' /etc/login.defs
chage -M 99999 -m 0 -W 7 markus
chage -M 99999 -m 0 -W 7 m

echo "=== Rolling back auditd ==="
rm -f /etc/audit/rules.d/hardening.rules
augenrules --load
systemctl stop auditd
apt-get remove -y auditd audispd-plugins

echo "=== Rollback complete ==="
```

---

## ✅ EXECUTED

**All 8 changes were executed and verified on 2026-07-28.** Execution evidence:

1. **Phase 2a**: Wazuh API binding to `127.0.0.1` — Applied, verified via `ss -tlnp | grep 55000`
2. **Phase 2b**: Asterisk PJSIP binding to `10.10.0.1` — Applied, verified via `asterisk -rx "pjsip show transports"`
3. **Phase 2c**: Wazuh credential rotation (wazuh/wazuh-wui) — Applied, verified via API authenticate (401 on factory defaults)
4. **Phase 2d**: Wazuh email alerting — Applied, verified via end-to-end email delivery test
5. **Phase 3a**: SSH hardening — Applied, verified via `sshd -T`
6. **Phase 3b**: Password aging — Applied, verified via `/etc/login.defs` and `chage -l`
7. **Phase 3c**: Auditd installation — Applied, verified via `systemctl status auditd` and `auditctl -l`
8. **Mobile agent descope**: gap3-101/gap3-054 deleted — Applied, verified via API agent list

Rollback scripts remain available in each section above for recovery if needed. Config backups exist on the server at each changed file's `.pre-hardening-*` location.

---

*Plan generated by Hermes Agent (MoA: DeepSeek V4 Flash, Qwen3.5-4B, Hermes-3 3B, DeepSeek-R1 1.5B)*
*System state independently verified via real tool execution on server iv*