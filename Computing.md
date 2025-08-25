# EC2
- Ephemeral (temp): Instance store (more IOPS/throughput than EBS)
- Persistent: like EBS
- Block Size * IOPS = Throughput (if supported end-to-end)
- Restart: same host, Start/Stop: new host/dynamic IP
- Storage Types:
  - Block: mount/boot (address blocks)
  - File: mount
  - Object: neither