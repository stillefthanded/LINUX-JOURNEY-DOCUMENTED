# Simulation 003 – Backup and Recovery

## Scenario
A company needed a simple backup system to protect departmental files against accidental deletion or data loss.

My task was to organise the files, create backups and test file recovery.

## Tasks Performed & Commands Used

**1. Created the departmental directories**
```bash
mkdir -p company/{Finance,HR,IT}
```

**2. Created sample files**
```bash
touch company/Finance/{payroll,budget}.txt
touch company/HR/{employees,recruitment}.txt
touch company/IT/{servers,network}.txt
```

**3. Added sample data**
```bash
echo "Annual company budget: 12000000" > company/Finance/budget.txt
```
Used `echo` with `>` to write sample information into files.

**4. Created a backup directory**
```bash
mkdir backups
```

**5. Backed up the company directory**
```bash
cp -r company backups/
```
Used `-r` to copy the directories and their contents.

**6. Compared the original files with the backup**
```bash
diff -r company backups/company
```
No output meant no differences were found.

**7. Simulated accidental data loss**
```bash
rm company/Finance/payroll.txt
```

**8. Restored the deleted file**
```bash
cp backups/company/Finance/payroll.txt company/Finance/
```
Copied the file back while keeping the backup copy intact.

**9. Created a compressed archive**
```bash
tar -cvf backups/company_backup.tar company/
gzip backups/company_backup.tar
```

**10. Inspected the archive**
```bash
tar -tzvf backups/company_backup.tar.gz
```

## What I Learned

I practised copying directories, creating archives, compressing files, comparing backups and recovering deleted data. I also learned why keeping backups separate from original files is important.
