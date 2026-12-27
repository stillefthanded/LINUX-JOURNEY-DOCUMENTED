# Simulation 005 — Northstar Digital Services

**Status:** In Progress

## 1. Scenario

Created a simulated company environment for Northstar Digital Services to practise Linux user management, departmental access control, directory permissions and ACLs.

## 2. Directory Setup

Created the company's root directory:

```bash
sudo mkdir -p /opt/northstar
```

Navigated into the directory:

```bash
cd /opt/northstar
```

Created departmental directories using brace expansion:

```bash
sudo mkdir -p {operations,engineering,archives}
```

Corrected a spelling mistake in the engineering directory:

```bash
sudo mv engineerng engineering
```

Inspected the directory structure:

```bash
tree -h
```

## 3. User and Group Management

Created the Operations department group:

```bash
sudo groupadd northstar_ops
```

Created Daniel's user account with a home directory and Bash shell:

```bash
sudo useradd -m -s /bin/bash daniel
```

Checked Daniel's user and group information:

```bash
id daniel
```

Added Daniel to the Operations group:

```bash
sudo usermod -aG northstar_ops daniel
```

Created the Engineering department group:

```bash
sudo groupadd northstar_eng
```

Created Grace's user account:

```bash
sudo useradd -m -s /bin/bash grace
```

Added Grace to the Engineering group:

```bash
sudo usermod -aG northstar_eng grace
```

Verified Grace's group membership:

```bash
id grace
```

## 4. Directory Ownership and Permissions

Assigned the Operations directory to its departmental group while retaining root as the owner:

```bash
sudo chown :northstar_ops operations
```

Assigned the Engineering directory to its departmental group:

```bash
sudo chown :northstar_eng engineering
```

Enabled setgid and configured permissions on both directories:

```bash
sudo chmod 2770 operations
sudo chmod 2770 engineering
```

Inspected ownership and permissions:

```bash
sudo stat -c '%A %a %U:%G %n' operations engineering
```

## 5. Testing Setgid

Created a report as Daniel:

```bash
sudo -u daniel touch operations/daniel-report.txt
```

Created an engineering file as Grace:

```bash
sudo -u grace touch engineering/grace-design.txt
```

Verified file ownership and group inheritance:

```bash
sudo ls -l operations/
sudo ls -l engineering/
```

Both files inherited their respective departmental groups because setgid was enabled on the parent directories.

## 6. Testing Departmental Isolation

Attempted to access Engineering as Daniel:

```bash
sudo -u daniel ls engineering/
```

Result: Permission denied.

Attempted to access Operations as Grace:

```bash
sudo -u grace ls operations/
```

Result: Permission denied before ACL configuration.

## 7. ACL Configuration

Inspected the existing access control list:

```bash
getfacl operations
```

Granted Grace read and traversal permissions on Operations without adding her to the Operations group:

```bash
sudo setfacl -m u:grace:r-x operations
```

Verified the updated ACL:

```bash
getfacl operations
```

Tested Grace's ability to list Operations:

```bash
sudo -u grace ls operations/
```

Result: Grace could see `daniel-report.txt`.

Tested whether Grace could create a file:

```bash
sudo -u grace touch operations/grace-test.txt
```

Result: Permission denied, as expected.

## 8. Current Position

Successfully configured departmental user accounts, group ownership, setgid inheritance and user-specific ACL permissions.

The next task is to test Grace's ability to read Daniel's report file and understand the difference between directory-level and file-level permissions.

**Environment:** Linux Mint 22.3 XFCE  
**Practice environment:** Personal Linux laptop  

