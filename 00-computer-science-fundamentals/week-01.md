# Week 1 — Computer Systems & Linux Baseline

## Learning objectives
- Explain the roles of CPU, cores, threads, RAM, swap, storage, kernel and user space.
- Trace a command from shell input to process execution and output.
- Inspect system capacity and current workload using standard Linux tools.
- Establish a baseline before beginning the six-month program.

## Concepts to understand
1. CPU: cores, threads, scheduling, user/system time, load average.
2. Memory: virtual memory, resident memory, page cache, swap and OOM.
3. Storage: block devices, partitions, filesystems, mount points and inode usage.
4. OS: kernel responsibilities, system calls, processes, file descriptors.
5. Boot and service lifecycle: high-level path from firmware/bootloader to init/systemd.

## Lab 1 — System inventory
Run and explain each command:

```bash
cat /etc/os-release
uname -a
lscpu
free -h
lsblk
df -hT
df -ih
uptime
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Record OS/kernel, CPU topology, memory/swap, disks/filesystems, uptime and top resource consumers. Redact hostnames or identifiers if needed.

## Lab 2 — Process observation
```bash
sleep 300 &
PID=$!
ps -o pid,ppid,stat,%cpu,%mem,cmd -p "$PID"
cat "/proc/$PID/status"
ls -l "/proc/$PID/fd"
kill "$PID"
```
Explain parent PID, process state, `/proc`, file descriptors and signal handling.

## Lab 3 — Safe resource observation
Use `top` or `htop`, `vmstat 1`, `iostat` (if installed) and `free -h`. Observe; do not run destructive stress tests on a work or shared machine.

## Baseline assessment
Answer before researching:
1. What is the difference between a CPU core and a hardware thread?
2. What happens between pressing Enter on a shell command and seeing its output?
3. What is the difference between free memory, available memory and swap?
4. What is a process? How is it different from a thread?
5. What work does the Linux kernel perform?
6. What could cause high CPU, and how would you identify the process?
7. Which commands show filesystem capacity, memory and process activity?
8. What does load average represent, and why is it not simply CPU percentage?

## Deliverable
Create `labs/week-01-system-inventory.md` using the lab template. Include sanitized command output, explanations and three observations.

## Suggested primary resources
- Linux man-pages: https://man7.org/linux/man-pages/
- The Linux kernel documentation: https://docs.kernel.org/
- Linux Journey: https://linuxjourney.com/
- Brendan Gregg — Linux Performance: https://www.brendangregg.com/linuxperf.html

## Definition of done
- [ ] Explain all five concept groups in your own words.
- [ ] Complete system inventory and process observation labs.
- [ ] Answer all eight assessment questions.
- [ ] Commit the lab report.
