# BackupVault — Native Salesforce Backup & Relational Disaster Recovery to Google Drive

[![Protected by BackupVault](https://getbackupvault.com/assets/badge-protected.svg)](https://getbackupvault.com/)

**100% Native Salesforce 2GP Managed Package** that backs up your Salesforce data, relationships, and large files directly into **your own Google Drive**—with **$0 vendor storage markup**, client-side AES-256 encryption, and zero-egress architecture.

- **Website:** [https://getbackupvault.com/](https://getbackupvault.com/)
- **Product Guide (Every Tab & Button):** [https://getbackupvault.com/product-guide.html](https://getbackupvault.com/product-guide.html)
- **Setup & Architecture Docs:** [https://getbackupvault.com/docs.html](https://getbackupvault.com/docs.html)
- **Git & Developer Info:** [https://getbackupvault.com/git-info.html](https://getbackupvault.com/git-info.html)

---

## Why BackupVault?

Most enterprise Salesforce backup vendors charge heavy per-GB storage markups and store your CRM data in their own third-party cloud. BackupVault takes a **Bring Your Own Storage (BYOS)** approach:

- **Zero Vendor Storage Markup:** Snapshots stream directly from Salesforce to your organization's Google Drive via OAuth 2.0 and Named Credentials.
- **Zero-Egress Architecture:** Your Salesforce records never rest on BackupVault servers.
- **100% Native Lightning Experience:** Installed as a Salesforce 2GP Managed Package with no external middleware required.

---

## Core Capabilities

### 1. Automated & On-Demand Snapshots
- **Full & Incremental Backups:** Run complete baseline snapshots or fast incremental delta backups capturing only changed records.
- **Daily Apex Cron Scheduling:** Configure daily backup times, object selection, and notification frequency from the Configuration Panel.
- **SOQL `WHERE` Filters:** Filter records per object with live schema and permission validation before saving.

### 2. Multi-Tier Relational DAG Restore & Preflight Checks
- **Dependency-Aware Ordering:** Restores parent and child objects in topological DAG order (e.g., Accounts → Contacts → Opportunities → Custom Objects) without orphan records or foreign-key errors.
- **Data Preview & Preflight Confidence:** Inspect sample rows, SHA-256 checksum verification, `+Insert / ~Update` estimates, tombstone counts, and **Safe to Restore?** confidence checks before writing any data.
- **Automation & Fallback Controls:** Supports audit field preservation, fallback owner assignment for inactive users, and automation bypass patterns.

### 3. Single-Record Time-Travel (`Browse & Restore`)
- Search backed-up snapshots by object, record name, or Salesforce ID.
- View side-by-side field-level diffs against live org data and roll back individual records in place.

### 4. Emergency CSV / JSONL Extraction
- Decrypt and export point-in-time snapshots directly from Google Drive to your browser—even if Salesforce is degraded or during an urgent audit.

### 5. Large File Streamer (`ContentVersion` & `Attachment`)
- Streams large binary files between Salesforce and Google Drive in chunks without hitting Apex heap limits.

### 6. Security, Licensing & Auditability
- **AES-256 Client-Side Encryption** + **SHA-256 Integrity Checksums** + **Key Vault** export/restore for sandbox refreshes and disaster recovery.
- **System Audit Logs** tracking backup runs, restores, configuration changes, and key operations.
- **Cryptographic HMAC-SHA256 Licensing** with offline key verification support.

---

## Quick Verification (Salesforce DX)

```bash
# List installed packages in your target org
sf package installed list --target-org my-prod-org

# Assign the BackupVault admin permission set
sf org assign permset --name Backup_Restore_Admin --target-org my-prod-org
```

---

## Links & Resources

- [Product Overview & Pricing](https://getbackupvault.com/)
- [Interactive Product Guide](https://getbackupvault.com/product-guide.html)
- [Post-Install & Google Drive Setup Guide](https://getbackupvault.com/docs.html#installation)
- [Salesforce Disaster Recovery Playbook](https://getbackupvault.com/articles/salesforce-disaster-recovery-playbook.html)
- [Restoring Parent-Child Relationships Guide](https://getbackupvault.com/articles/salesforce-relationship-restore-guide.html)
- [Recovery Guarantee & Failover Policy](https://getbackupvault.com/recovery-guarantee.html)
