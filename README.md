# My Homelab
This repository contains the public features, scripts, and documentation of my homelab (currently needing to be brought up to date).


# Current Features
- Tailscale across all machines. SSH and subnet routing enabled on select machines.
- Agent harness driver T3 Code over T3 Connect and Tailscale SSH connected to virtualised Debian machines setup as agent sandboxes (Plato and Socrates).
- Remote Git server for private repositories (to be migrated to a more robust and secure solution).

# Current Hardware

## Machines
| Name         | Description                    | Current Use           |
|--------------|--------------------------------|-----------------------|
| Sisyphus     | Always-on Raspberry Pi 5 (Home) | Remote subent access |
| Plato        | Always-on old Acer laptop (Remote #1) | Virtualised agent-sandboxes, critical data redundancy |
| Socrates     | Always-on Lenovo Thinkpad (Remote #1) | Virtualised agent-sandboxes, bulk remote storage, data redundancy |
| Relentless   | Sometimes-on Acer Nitro 5 Gaming Laptop (Home) | CUDA development, model training, heavy simulations |

## Storage
| Description            | Use                    |
|------------------------|------------------------|
| 2x 4TB Seagate External HDD (Socrates) | Bulk data replication (not RAID) |
| 1x Internal 1TB HDD (Plato) | Additional replication of critical data |
