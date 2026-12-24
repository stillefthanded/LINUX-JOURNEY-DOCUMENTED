# Simulation 002 – New Employee Onboarding

## Scenario

A new employee, Micheal, had joined the development department.

My task was to:

- Create a Linux account for Micheal.
- Create a group called `developers`.
- Add Micheal to the group.
- Create a shared projects directory.
- Configure permissions so developers could work in the directory while other users were denied access.

## Tasks Performed and Commands Used

1. **Created Micheal's Linux account:**
   `sudo useradd -m Micheal`

2. **Created the developers group:**
   `sudo groupadd developers`

3. **Added Micheal to the group:**
   `sudo usermod -aG developers Micheal`

   `-aG` adds a supplementary group without replacing existing supplementary group memberships.

4. **Created the shared projects directory:**
   `sudo mkdir -p /srv/company/projects`

5. **Changed group ownership:**
   `sudo chown :developers /srv/company/projects`

6. **Configured permissions and setgid:**
   `sudo chmod 2770 /srv/company/projects`

   The 2 enables setgid, while 770 gives the owner and group full permissions and denies access to others.

## Verification

- Used `id Micheal` to confirm group membership.
- Used `stat -c '%A %a %U %G' /srv/company/projects` to inspect permissions and ownership.
- Created a test file as Micheal to confirm group inheritance.
- Tested access using the `nobody` account and received Permission denied.

## What I Learned

I learned how to create Linux users and groups, manage group membership, configure directory permissions and use setgid to ensure new files inherit the directory's group.
