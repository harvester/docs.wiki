The following table lists Harvester knowledge base (KB) articles alongside product management (PM) decisions and current documentation status.

- PM conducted the initial assessment on July 23, 2026, and has not been updated since.
- All CVE-related articles are currently marked `TBD` pending the development of a broader strategy for security content.
- Migration of items marked `Move to Prime doc` is temporarily paused until the overall Prime documentation strategy is reevaluated.

| Published | Title | PM Decision | Writer Notes |
| :--- | :--- | :--- | :--- |
| 2026/10/13 | [Using NetApp Storage on Harvester](https://harvesterhci.io/kb/install_netapp_trident_csi) | TBD | |
| 2026/08/31 | [Preserving a manually configured KubeVirt live migration configuration](https://harvesterhci.io/kb/preserve_kubevirt_migration_configuration_before_upgrade) | TBD | |
| 2026/08/17 | [[CVE-2026-13622]: virt-handler migration proxy follows symlinks, allowing container escape to host](https://harvesterhci.io/kb/cve-2026-13622) | TBD | |
| 2026/07/27 | [Longhorn V2 Data Engine Kernel Workqueue Lockup](https://harvesterhci.io/kb/longhorn-v2-workqueue-lockup) | TBD | |
| 2026/07/13 | [Januscape: Guest-to-Host Escape in KVM/x86 - CVE-2026-53359](https://harvesterhci.io/kb/2026/07/13/januscape-cve) | TBD | |
| 2026/06/24 | [How Harvester Eliminates Virtual Machine OOM Killers](https://harvesterhci.io/kb/how_harvester_eliminates_vm_oom_killers) | Move to Prime doc | |
| 2026/05/14 | [Upstream Ingress-Nginx CVEs - CVE-2026-42945, CVE-2026-42946, CVE-2026-40701, CVE-2026-42934](https://harvesterhci.io/kb/2026/05/14/nginx-rift-cve) | TBD | |
| 2026/05/06 | [Regaining Admin/Root Acccess (Lost Password)](https://harvesterhci.io/kb/regain_admin_access) | Rewrite and add to SUSE Virtualization doc | Done (Jillian) |
| 2026/02/26 | [Upstream Ingress-Nginx CVEs - CVE-2025-15566, CVE-2026-1580, CVE-2026-24512, CVE-2026-24513, and CVE-2026-24514](https://harvesterhci.io/kb/2026/02/23/nginx-ingress-cve) | TBD | |
| 2025/12/09 | [Troubleshooting VM Live Migration Issues Caused by Node Selectors](https://harvesterhci.io/kb/troubleshooting_vm_scheduling_issues_nodeselector) | Support TID | |
| 2025/12/08 | [VM Network Slowness Due to GRO and GSO Offloading Issue](https://harvesterhci.io/kb/disable_gro_gso_offload) | Support TID | |
| 2025/11/04 | [Kubernetes VolumeAttachment vs Longhorn VolumeAttachment](https://harvesterhci.io/kb/k8s-vs-longhorn-volumeattachment) | Rewrite and add to SUSE Virtualization doc | |
| 2025/10/07 | [VM Data Consistency for External CSI Storage Backup with Velero](https://harvesterhci.io/kb/2025/10/07/velero-backup-filesystem-freeze) | Keep in Harvester KB | |
| 2025/09/30 | [Setting up a common CPU model for virtual machine migration](https://harvesterhci.io/kb/setup_common_cpu_model_for_vm_live_migration) | Rewrite and add to SUSE Virtualization doc | P1 (Linked from [CPU Model Selection](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/vm-resources/cpu-model-selection.html) |
| 2025/09/16 | [How to create an SSH user for Harvester nodes](https://harvesterhci.io/kb/how_to_create_ssh_user) | Rewrite and add to SUSE Virtualization doc | Done (Jillian) |
| 2025/09/08 | [Force Reschedule Non-Ready Virtual Machines During Node Outage](https://harvesterhci.io/kb/force_reschedule_non_ready_virtual_machines_during_node_outage) | Support TID | |
| 2025/07/09 | [Handling Disks That Don't Appear in the Harveser GUI](https://harvesterhci.io/kb/handle_disks_without_wwns) | Move to Prime doc | |
| 2025/05/26 | [External CSI Storage Backup and Restore With Velero](https://harvesterhci.io/kb/2025/05/26/velero-backup-restore) | Keep in Harvester KB | |
| 2025/05/08 | [Using Pod Security Standards (PSS) in Harvester To Enforce Secure Workload Isolation](https://harvesterhci.io/kb/2025/05/08/using-pod-security-standard) | Rewrite and add to SUSE Virtualization doc | P1 (linked from [Cluster Pod Security Standards](https://documentation.suse.com/cloudnative/virtualization/latest/en/security-resilience/pod-security-standards.html) |
| 2025/03/25 | [CVE-2025-1974: ingress-nginx admission controller RCE escalation](https://harvesterhci.io/kb/2025/03/25/cve-2025-1974) | TBD | |
| 2025/03/14 | [Harvester ISO boot fails with SBAT error](https://harvesterhci.io/kb/iso_boot_fails_with_sbat_errror) | Support TID | |
| 2024/11/28 | [KubeVirt Certificates Rotation](https://harvesterhci.io/kb/kubevirt_certificates_rotation) | Rewrite and add to SUSE Virtualization doc | |
| 2024/07/22 | [Shutdown and Restart a Harvester Cluster](https://harvesterhci.io/kb/shutdown_and_restart_a_harvester_cluster) | Rewrite and add to SUSE Virtualization doc | |
| 2024/05/31 | [Best Practices for Harvester Security](https://harvesterhci.io/kb/harvester_security_best_practices) | Move to Prime doc | |
| 2024/05/17 | [Renew Harvester Cloud Credentials](https://harvesterhci.io/kb/renew_harvester_cloud_credentials) | Move to Prime doc | |
| 2024/03/05 | [Configuring Harvester to Boot from an iSCSI Root Disk in Special Circumstances](https://harvesterhci.io/kb/install_iscsi_firmware_install_boot) | Move to Prime doc | |
| 2024/01/30 | [Mitigating filesystem trim Risk](https://harvesterhci.io/kb/the_potential_risk_with_filesystem_trim) | Rewrite and add to SUSE Virtualization doc | |