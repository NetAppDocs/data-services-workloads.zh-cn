# Configuration analysis quick reference

NetApp Workload Factory analyzes Amazon FSx for NetApp ONTAP, database, and VMware configurations every day. In the Well-architected dashboard, each configuration is marked optimized or not optimized.

Workload Factory can fix some issues for you. For other issues, it shows the change to make. Dismiss checks that do not apply to your environment. You can also write custom rules in plain language, test them with a dry run, and schedule them.

## Requirements

| Workload | What you need |
| --- | --- |
| Storage | Associate a link. Grant view, planning, and analysis permissions in the AWS account. |
| Databases | **One-time assessment:** provide credentials for the Microsoft SQL Server instances or Oracle databases you want to analyze. Workload Factory does not store those credentials. **Continuous assessment:** register the resources, associate a link, and grant permissions in the AWS account. |
| VMware | Associate a link. Grant view, planning, and analysis permissions for VMware workloads. Have at least one discovered Amazon Elastic VMware Service (EVS) environment in the AWS account. |

## Storage configurations

These checks apply to FSx for ONTAP file systems. They are grouped by Well-Architected Framework pillar.

Checks that apply only to database volumes, including snapshot policy, thin provisioning, and block-device space settings, are in [Database configurations](#database-configurations).

### Reliability

| Check | Action |
| --- | --- |
| Volume backups | Back up volumes so you can meet retention and compliance requirements. |
| Snapshot policy | Schedule local snapshots for volumes that do not host databases. |
| Cross-region replication | Replicate data to another AWS region. |
| SSD capacity headroom | Keep SSD tier utilization below 80%. |
| Replication policy labels | Use the same snapshot policy labels on the source volume and in the replication policy. |
| File object capacity | Keep file capacity (inode) utilization below 80%. |
| Host failover connection | Connect hosts to the failover node. |

### Security

| Check | Action |
| --- | --- |
| Ransomware protection (ARP/AI) | Enable Autonomous Ransomware Protection with AI (ARP/AI) on every volume. |
| iSCSI protocol access | Do not allow NAS access on volumes that serve application data over iSCSI. |
| ARP/AI with multiple block devices | Keep one block device on each volume so ARP/AI covers that volume. |
| Kubernetes iSCSI authentication | Use bidirectional CHAP for Trident iSCSI backends. |
| `showmount` | Disable `showmount` on the application storage VM. |

### Operational excellence

| Check | Action |
| --- | --- |
| Automatic capacity management | Enable automatic capacity management so the SSD tier stays under the threshold. |
| Volume capacity headroom | Keep volume utilization below 80%. Add capacity manually or with volume autogrow. |
| FlexCache write mode | Use write-around mode for read-heavy workloads with small files. Use write-back mode for write-heavy workloads with large files. |
| FlexCache replica size | Enable volume autosize and scrubbing on cache volumes. |
| Host-visible capacity reporting | Enable host-visible capacity reporting. |
| LUN OS type | Match the ONTAP LUN operating system type to the host partitioning scheme. |
| AWS Transform MGN | Configure FSx for ONTAP connectivity and API authentication before you use the file system with AWS Transform MGN. |
| Kubernetes storage VM | Use a dedicated storage VM for Kubernetes workloads. |
| Initiator group OS | Match the initiator group (igroup) operating system to the host operating system. |

### Cost optimization

| Check | Action |
| --- | --- |
| Cold data tiering | Enable cold data tiering on volumes that store general data. |
| Storage efficiencies | Enable compaction, compression, and deduplication. |
| Backup expiration | Delete manual backups of volumes that were deleted, and delete backups older than two weeks that you no longer need. |
| Snapshot expiration | Delete old or manually created snapshots that you no longer need. |
| Inactive block devices | After seven days without use, archive the data or delete the block device. |
| Overprovisioned SSD capacity | Reduce the SSD tier and keep a 20% free-space buffer. |
| Inactive NAS volumes | After 31 days without use, archive or delete the NAS volume. |
| Clone cleanup | Delete volume clones older than 30 days. |

For SQL Server and Oracle tiering, see [Database configurations](#database-configurations).

### Performance efficiency

| Check | Action |
| --- | --- |
| FlexGroup volume rebalance | Rebalance FlexGroup volumes after you scale out. |
| FlexVol volume rebalance | Rebalance FlexVol volumes after you scale out. |
| Volume space management | Enable coordinated volume space management. |

## Database configurations

These checks apply to Microsoft SQL Server and Oracle deployments on FSx for ONTAP. File-system checks that apply to every volume, including cross-region replication, storage efficiencies, volume backups, and clone cleanup, are in [Storage configurations](#storage-configurations).

### SQL Server and Oracle

| Check | Action |
| --- | --- |
| File system headroom | Keep free file system capacity above the total size of the volumes. |
| Thin provisioning | Thin-provision the volumes. |
| Autosize | Turn on autosize and set the mode to `grow`. |
| Block-device space | Configure space reservation, space allocation, and fractional reserve on LUNs used by database hosts. |
| Snapshot reserve | Set the snapshot reserve to 0% and enable snapshot autodelete. |
| Low space | Expand the volume before you delete snapshot copies. |
| Tiering | Use the snapshot-only tiering policy. Tier snapshot data after a seven-day cooling period, and keep active data on the SSD tier. |
| Scheduled snapshots | Set the snapshot policy to `None` for SQL Server, Oracle, SAP HANA, MySQL, and PostgreSQL volumes. Use NetApp SnapCenter for application-consistent snapshots. |
| Backups | Use FSx for ONTAP backups or AWS Backup. Do not run both for the same data. |
| Operating system patch | Apply the current operating system patches. |

### Microsoft SQL Server

| Check | Action |
| --- | --- |
| Storage tier | Use the primary SSD tier for performance-sensitive SQL workloads. |
| Log drive size | Size the log drive so it does not fill. |
| TempDB drive size | Size TempDB so queries have enough space. |
| Data and log placement | Place `.mdf` and `.ldf` files on different volumes. |
| TempDB placement | Place TempDB on a dedicated drive. |
| MPIO | Use five MPIO sessions for each iSCSI target interface, monitor path status, and set the host timeout to 60 seconds. |
| NTFS allocation unit | Set the NTFS allocation unit size to 64K. |
| Compute size | Match the EC2 instance size to workload demand. |
| Network adapter | Configure Receive Side Scaling (RSS). Validate the settings before production use. |
| MTU | Use the same Maximum Transmission Unit (MTU) on the EC2 instance and on the FSx for ONTAP paths. |
| License | Review SQL Server license usage on the host. |
| SQL Server patch | Apply the current SQL Server patches. |
| MAXDOP | Set MAXDOP from a workload test. Values of 4, 8, or 16 are typical starting points. |
| Cluster quorum | Configure quorum for failover cluster instances. |
| Drive letters | Use the same drive letters on every node. |
| Heartbeat | Tune heartbeat settings so the cluster detects real failures without failing over unnecessarily. |
| Shared storage | Make every shared iSCSI LUN accessible from both failover cluster nodes. |
| SQL Server service | Confirm the service account, startup type, and dependencies. |

### Oracle

| Check | Action |
| --- | --- |
| Swap space | Set swap space from the amount of RAM. |
| File placement | Use a separate volume for archive logs, data files, control files, redo logs, and temp files. |
| Oracle binaries | Place Oracle binaries on a dedicated volume. |
| NFS for dNFS | Disable `nfs-rootonly` when you use Direct NFS (dNFS). |
| Binaries export policy | Include superuser and setuid permissions in the export policy for Oracle binaries on NFS. |
| ASM | Use Oracle Automatic Storage Management (ASM) for iSCSI storage on FSx for ONTAP. |
| ASM disk groups | Spread LUNs across the ASM data, redo log, and archive log disk groups. |
| ASM redundancy | Use EXTERNAL redundancy for ASM disk groups on FSx for ONTAP iSCSI LUNs. |
| ASM block size | Align ASM Filter Driver (AFD) and ASMLib with the logical block size of the FSx for ONTAP storage. |
| TCP slot table | Set the TCP slot table to 128 for Oracle workloads on NFS. |
| NFS mount options | Use the recommended NFS mount options for database files and for the Automatic Diagnostic Repository (ADR) home. |
| NFSv4 domain | Use the same NFSv4 domain name on the host and on the NFS server. |
| NFS caching | On standalone deployments, do not disable host NFS caching. |
| dNFS | Enable dNFS. |
| dNFS name resolution | Do not use round-robin name resolution with dNFS. |
| `oranfstab` | Confirm that `oranfstab` is correct for dNFS. |
| dNFS shared cache | Use `nosharecache` when dNFS is enabled and one volume is mounted more than once on a server with nested NFS mounts. |
| Transparent huge pages | Disable Transparent Huge Pages (THP). |
| TCP options | Enable TCP timestamps, SACK, and window scaling. |
| File system I/O | Set `filesystemio_options` to `setall`. If you move away from buffered I/O, adjust the system global area (SGA) size. |
| Multiblock read count | Remove `db_file_multiblock_read_count` so Oracle sets it. |
| Critical Patch Updates | Apply the current Oracle Critical Patch Updates. |

## VMware configurations

These checks apply to Amazon Elastic VMware Service (EVS) environments.

### Reliability

| Check | Action |
| --- | --- |
| EVS environment resiliency | Place all cluster nodes in one partition placement group that has four or more partitions. |

### Security

| Check | Action |
| --- | --- |
| Cluster node management | Enable EC2 stop protection and termination protection. Manage ESXi nodes from vCenter or another VMware management tool. |
