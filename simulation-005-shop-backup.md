# Simulation 005: Monday at Mama Njeri's online shop

## Scenario
This was a guided practice scenario. I am the only sysadmin at a small
online shop. On Monday morning Amina reports that the laptop fan is
screaming, everything is slow and the orders backup did not run.
Brian, who set up the backup, left on Friday. The boss wants a backup
before 9.

## The runaway process
- Found it with `ps aux --sort=-%cpu | head -5`.
  A `yes` process run by `dev_brian` (PID 10659) was using 99.7% CPU.
- Stopped it with `sudo kill 10659`.
- Checked it was gone with `ps -fp 10659`.

## Brian's account
- Locked and expired it with `sudo usermod -L -e 1 dev_brian`.
- Checked with `sudo chage -l dev_brian`.
- I locked it instead of deleting it so his files and history remain.

## The backup: three problems
1. The script had no execute (x) permission.
   Fix: `sudo chmod 750 /srv/shop/scripts/backup.sh`
2. The folder name was misspelled in the script (`dta`, not `data`).
   Fix: corrected it with `sudo nano`.
3. Only root could write to the backups folder.
   Fix: `sudo chown :webteam /srv/shop/backups`
   then `sudo chmod 2770 /srv/shop/backups`

## Proof it worked
`dev_amina` ran the script with no errors, and
`sudo tar -tzf /srv/shop/backups/orders-2026-12-28.tar.gz`
listed `orders.csv`.

## What I learned
- A script needs x permission before it can be run directly.
- To create a file, a user needs write permission on the folder.
- setgid (the 2 in 2770) makes new files take the folder's group.
- Investigate before changing anything.
