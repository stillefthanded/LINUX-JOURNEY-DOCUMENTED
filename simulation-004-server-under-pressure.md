# Simulation 004 – Server Under Pressure

## Scenario
A company's employees reported that its server was responding slowly. As a junior Linux administrator, my task was to investigate system performance, identify resource-heavy processes and practise managing them.

## Tasks Performed & Commands Used

**1. Checked system uptime and load averages**
```bash
uptime
```
Used to check how long the system had been running and view its 1, 5 and 15-minute load averages.

**2. Checked memory and swap usage**
```bash
free -h
```
Used to inspect available RAM, memory usage and swap consumption.

**3. Identified processes consuming the most CPU**
```bash
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -n 10
```
Displayed the top processes ranked by CPU usage.

**4. Investigated a specific process**
```bash
ps -fp 4498
```
Inspected the process owner, PID, parent PID, start time and command.

**5. Monitored a process in real time**
```bash
top -p 4498
```
Observed CPU usage over time instead of relying on a single reading.

**6. Located processes by name**
```bash
pgrep yes
```
Used to find the PID of a running process by its name.

**7. Terminated a process using its PID**
```bash
kill 13500
```
Sent a termination signal to a test process.

**8. Terminated processes by name**
```bash
killall yes
```
Stopped running test processes named `yes`.

**9. Started a process with a lower scheduling priority**
```bash
nice -n 10 yes > /dev/null &
```
Started a background process with a nice value of 10.

**10. Inspected and adjusted process priority**
```bash
ps -p 14176 -o pid,ni,pri,comm
renice 15 -p 14176
```
Checked the process's nice value and lowered its scheduling priority further.

**11. Monitored overall CPU utilisation**
```bash
top
```
Used the CPU summary to observe user time, system time, idle time and I/O wait.

## Findings

- Initial load averages were 2.35, 2.13 and 1.62.
- Memory and swap usage were inspected.
- A Brave renderer process initially showed high CPU usage, but its usage fluctuated during monitoring.
- Later load averages decreased to 0.46, 0.71 and 0.92.
- CPU idle time was observed at 60% during a later check.
- The original cause of the elevated system load was not conclusively established.

## What I Learned

I learned how to investigate system performance, identify resource-heavy processes, monitor CPU utilisation, manage process priority and terminate processes.

Most importantly, high CPU usage does not automatically mean a process should be terminated. An administrator should investigate first and understand what the process is doing.
