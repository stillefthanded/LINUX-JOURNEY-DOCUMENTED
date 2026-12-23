# Simulation 001 – The Messy Server

## The Scenario

I was given access to a poorly organised company server. My job was to organise its files, create the necessary directories, manage users and groups, and configure permissions so that employees could access only what they needed.

## What I Did

- Created a company directory structure for Finance, HR and IT.
- Practised navigating directories and managing files using `cd`, `pwd`, `ls`, `mkdir`, `touch` and `mv`.
- Learned how Linux permissions work using `chmod`.
- Created a user called `John` and a group called `developers`.
- Added John to the developers group.
- Changed the group ownership of the Projects directory.
- Restricted access to the Projects directory using `chmod 770`.

## Commands I Practised

'bash
mkdir -p
touch
mv
ls -l
chmod
chown
groupadd
useradd
usermod
getent
id
stat


## What I Learned

I now understand how Linux organises files, manages users and groups, and controls access through permissions.

I also explored directory group inheritance using setgid, but I haven't successfully configured it yet. I'll investigate that further.

Simulation 001 – Mostly completed.
