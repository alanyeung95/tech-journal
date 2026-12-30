# RAID (Redundant Array of Independent Disks)

A storage virtualization technology that combines multiple physical disk drives into one or more logical units for data redundancy, performance improvement, or both.

## Key Concepts
* **Striping:** Splitting data into blocks and spreading them across multiple drives simultaneously. Boosts read/write speed, offers **no redundancy**.
* **Mirroring:** Copying identical data to two or more drives simultaneously. High fault tolerance and fast reads, **50% capacity loss**.
* **Parity:** A calculated bitwise value (using XOR) stored across drives to reconstruct lost data if a drive fails. Saves space compared to mirroring, but incurs a **write performance penalty** (calculating parity).

---

## Common RAID Levels

| Level | Technique | Min Disks | Fault Tolerance | Usable Capacity | Read / Write Speed | Best Use Case |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **RAID 0** | Striping | 2 | None (0 drives) | 100% ($N$) | Very Fast / Very Fast | Temp files, video editing, gaming (non-critical data) |
| **RAID 1** | Mirroring | 2 | 1 drive failure | 50% ($N/2$) | Fast / Normal | OS boot drives, small critical databases |
| **RAID 5** | Striping + Single Parity | 3 | 1 drive failure | $N - 1$ | Fast / Slow (parity overhead) | File servers, backups, read-heavy workloads |
| **RAID 6** | Striping + Double Parity | 4 | 2 drive failures | $N - 2$ | Fast / Very Slow (2x parity) | Large archival arrays, massive HDDs (long rebuild times) |
| **RAID 10** | Mirroring + Striping (1+0) | 4 | 1 drive per mirrored pair | 50% ($N/2$) | Very Fast / Fast | High-IOPS databases (MySQL, PostgreSQL), heavy writes |

---

### RAID example
![Alt text](https://cdn.diskinternals.com/media/uploaded-files/0_RBzzbVleWvZUNwF9.jpg)

![Alt text](https://miro.medium.com/v2/resize:fit:1400/1*8qTKvJQTAfrAYEz2S9n6AQ.png)


## Performance & Trade-off Summary
* **Write Penalty:** RAID 5 and RAID 6 must read old data/parity, recalculate new parity, and write both back. Avoid them for write-heavy workloads (like transactional databases).
* **Rebuild Risk (URE):** During a RAID 5 rebuild, heavy stress on remaining large disks increases the risk of a second drive failing or hitting an Unrecoverable Read Error (URE), causing total data loss. Use **RAID 6** or **RAID 10** for large drives.
* **Hardware vs. Software RAID:**
  * *Hardware RAID:* Uses a dedicated physical controller card (with onboard cache/battery). Offloads CPU, OS-independent.
  * *Software RAID:* Managed by the OS (e.g., Linux `mdadm`, ZFS). Cheaper, flexible, avoids proprietary hardware lock-in.

