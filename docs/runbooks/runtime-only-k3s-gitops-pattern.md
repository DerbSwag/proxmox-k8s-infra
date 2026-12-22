# Runtime-Only K3s Node Hardening & Strict GitOps Pattern

> **Scope:** Sanitized Home Lab / Demo reference pattern.

## Problem

Storing Git repositories, GitHub deploy keys, personal SSH credentials, or temporary container image `.tar` build artifacts directly on Kubernetes control-plane and worker nodes increases blast radius and causes configuration drift.

## Architecture

1. **Purge Development State from Cluster Nodes:**
   - Control plane (`k8s-master`) and workers (`k8s-worker-01`, `k8s-worker-02`) run strictly as **Runtime-Only Nodes**.
   - No local `~/repos/`, `.gitconfig`, or GitHub SSH deploy keys exist on cluster nodes.
2. **Workstation-Only GitOps Workflow:**
   - All manifest edits, Helm value updates, CI validation (`validate.yml`), and Git commits/pushes occur exclusively on the administrator workstation.
   - Argo CD reconciles desired state from GitHub `main` into the K3s cluster (`auto-sync` + `self-heal`).
3. **Offline Image Transfer Hygiene (`imagePullPolicy: Never`):**
   - When importing locally built `.tar` images into `containerd` (`ctr -n k8s.io images import`), delete staging `.tar` files immediately after rollout verification and prune unused images (`crictl rmi --prune`).
4. **Operational Script Hygiene:**
   - System scripts (e.g., `k3s-backup.sh`) are version-controlled on the workstation, deployed to `/usr/local/bin/`, stripped of CRLF endings, and syntax-checked (`bash -n`) on target hosts.

## Verification Checklist

- Confirm no `.git` directories or GitHub SSH keys remain on K3s nodes.
- Confirm Argo CD applications report `Synced` and `Healthy` against `origin/main`.
- Confirm unused containerd images and temporary `.tar` archives are cleaned up post-rollout.
