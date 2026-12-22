# Anti-Ransomware PBS Backup Pattern (ZFS Mirror + Least-Privilege Token)

> **Scope:** Sanitized Home Lab / Demo reference pattern (`192.0.2.0/24` RFC 5737 addressing).

## Problem

Traditional NFS/SMB backup shares mounted read-write on production hypervisors allow a compromised host or guest to delete or encrypt existing backup archives.

## Architecture

1. **Dedicated Backup Target (`pve-03`):**
   - Proxmox Backup Server (PBS) runs on a dedicated ZFS Mirror pool (`pve03-backup`, RAID-1) with scheduled scrub and checksum verification.
2. **Append-Only Client Credentials:**
   - Proxmox VE clients authenticate to PBS (`192.0.2.13:8007`) using a scoped API token (`pve-cluster@pbs!backup`) granted **`DatastoreBackup` only**.
   - Clients can write new incremental snapshots, **cannot** prune, forget, or destroy existing datastore snapshots from the client side.
3. **Server-Side Lifecycle & Verification:**
   - Retention (`Prune`: 7 daily / 4 weekly / 3 monthly), `Garbage Collection`, and `Verify Checksum` run strictly on the PBS host schedule.
4. **3-2-1 Layering:**
   - Combine daily PBS incremental backups (`04:00`) with weekly throttled `vzdump` (`bwlimit`, `ionice`) and off-node `rsync` replication (`05:30`) for host configurations and database GFS archives.

## Verification Checklist

- Confirm PBS datastore status is `active` across all cluster nodes (`pvesm status`).
- Confirm client API token lacks `DatastorePower` / `DatastoreModify` privileges.
- Periodically verify snapshot readability and run a sandbox restore drill.
