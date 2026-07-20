# Nagios / Icinga check for ZFS pool space and dataset / ZVOL allocation
This Nagios / Icinga plugin checks the available space on a ZFS pool - including the space allocation of ZVOLs in thin / thick provisioning setups, where most alternative plugins do not warn when ZVOLs allocations .
checks available/used space and free percentage on ZFS pools, filesystems and zvols - support for zvol allocation (volsize vs. actual allocated blocks, thin provisioning awareness).
## Usage
```
check_zfs_space -p <pool> -w <warn%> -c <crit%> [-W <zvol_warn_gb>] [-C <zvol_crit_gb>]

Options:
  -p <pool>      ZFS Pool name (default: tank)
  -w <percent>   Pool warning threshold % (default: 75)
  -c <percent>   Pool critical threshold % (default: 85)
  -W <GB>        zvol warning if free < X GB (default: 80)
  -C <GB>        zvol critical if free < X GB (default: 40)
  -h             Show help
```

## Examples

```
check_zfs_space -w 40 -c 50 -W 80 -C 50
WARNING: Pool tank 45% used (1.19T free) | All zvols OK | pool_tank_used=45%;40;50
```
```
check_zfs_space -p tank -w 40 -c 50 -W 800 -C 50
WARNING: Pool tank 45% used (1.19T free) | Affected zvols: WARN:tank/backups(347GB),WARN:tank/backups/dom0(347GB),WARN:tank/dn42_rt1(347GB),
```
