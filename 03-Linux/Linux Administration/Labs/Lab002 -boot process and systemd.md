## Nimbus Boot Analysis

Failed Services:
- None

Boot Time:
- Total: 48.041 seconds

Breakdown:
- Firmware: 22.592s
- Bootloader: 4.192s
- Kernel: 517ms
- Initrd: 5.192s
- Userspace: 15.546s

Observations:
- No systemd failures detected.
- Largest delay occurs before Linux starts.
- Kernel startup is fast.
- Userspace startup is normal for desktop environment.

- systemd services completed successfully.
- Boot delay investigation moved to userspace services.
- Need to identify longest startup services using systemd-analyze blame.

## Boot Blame Analysis

Top startup items:

- fstrim.service: 15.408s
  - SSD maintenance service
  - Investigating why it ran during boot

- NetworkManager-wait-online.service: 11.548s
  - Waits for network availability
  - Common desktop delay

Other delays:
- TPM initialization
- rfkill devices
- serial device discovery

Assessment:
No failed services.
Most delays appear to be hardware detection or normal maintenance tasks.

## fstrim Investigation

Service:
fstrim.service

Purpose:
Periodic SSD TRIM maintenance.

Result:
Successful.

Details:
- /boot/efi trimmed: 1 GiB
- Root filesystem trimmed: 882 GiB

Status:
Inactive (dead) because service is oneshot and exits after completion.

Timer:
fstrim.timer enabled.
Runs weekly.

Assessment:
Normal behavior. No action required.

## Critical Chain Analysis

Command:
systemd-analyze critical-chain

Key findings:

- graphical.target reached at 10.903s
- NetworkManager.service started at 3.573s
- NetworkManager.service took only 423ms
- NetworkManager-wait-online.service appeared high in `systemd-analyze blame`
  but did not appear in the critical chain to graphical.target.
- Therefore, NetworkManager-wait-online is not currently identified as the
  primary boot bottleneck.
- plymouth-quit-wait.service appears on the critical chain and took 2.709s.

Important lesson:

A service appearing high in `systemd-analyze blame` does not automatically
mean it is delaying the boot process. `critical-chain` helps identify
dependencies that actually affect the path to the target.

## Plymouth Investigation

Service:
plymouth-quit-wait.service

Purpose:
Waits for the boot process to finish before Plymouth exits.

Status:
active (exited)

Result:
Successful, status=0/SUCCESS.

Journal:
- Started at 22:23:30
- Finished at 22:23:33
- Approximately 3 seconds

Assessment:
Healthy. No failure detected.

Important lesson:
`active (exited)` does not necessarily indicate a problem.
For services that perform a task and then exit, it can represent
successful completion.

## Service Investigation: chrony

Service:
chrony.service

Purpose:
Provides network time synchronization using NTP.

systemd status:
- Loaded: yes
- Enabled: yes
- Active: running

Application verification:

### chronyc sources -v

- Multiple Canonical NTP sources available.
- One source marked `*`, indicating the current best source.
- Multiple sources marked `+`, indicating usable combined sources.
- Reachability register: 377.
- Sources are reachable and functioning.

### chronyc tracking

- Stratum: 3

- System time offset: ~0.46 ms slow
- RMS offset: ~0.70 ms
- Leap status: Normal

Assessment:
chrony.service is running correctly and the system clock is
synchronized to upstream NTP sources.

Important lesson:
A service being `active (running)` only proves the process is alive.
Application-specific commands are needed to verify that the service
is actually performing its intended function.

# Lab 002 - Linux Boot Process and systemd

**Status:** Complete  
**System:** Nimbus  
**OS:** Ubuntu 26.04 LTS  
**Focus:** Linux boot process, systemd, service management, and troubleshooting

---

## Objectives

- Understand the Linux boot process
    
- Understand systemd and service units
    
- Analyze boot performance
    
- Read service status
    
- Manage services
    
- Read service logs
    
- Troubleshoot and recover a service
    

---

## Commands Practiced

### Boot Analysis

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

### Service Inspection

```bash
systemctl status <service>
systemctl is-active <service>
systemctl is-enabled <service>
systemctl --failed
systemctl list-units --type=service --state=running
```

### Service Management

```bash
sudo systemctl start <service>
sudo systemctl stop <service>
sudo systemctl restart <service>
```

### Logs

```bash
journalctl -u <service> -b
```

### Application-Level Verification

```bash
chronyc sources -v
chronyc tracking
```

### systemd Configuration

```bash
sudo systemctl daemon-reload
```

---

## Linux Boot Analysis

Nimbus boot analysis:

```text
Total:     48.041s
Firmware:  22.592s
Loader:     4.192s
Kernel:     0.517s
Initrd:     5.192s
Userspace: 15.546s
```

### Findings

- No failed systemd services were detected.
    
- The largest portion of total boot time occurred before Linux started.
    
- Kernel startup was fast.
    
- Linux reached `graphical.target` at approximately 10.9 seconds in the critical chain.
    
- The 48-second total boot time therefore does not represent 48 seconds of Linux startup.
    
- Firmware accounted for approximately 22.6 seconds.
    

---

## `systemd-analyze blame`

Largest entries included:

```text
15.408s fstrim.service
11.548s NetworkManager-wait-online.service
```

### fstrim

Investigated with:

```bash
systemctl status fstrim.service
systemctl status fstrim.timer
```

Findings:

- `fstrim.service` is a oneshot service.
    
- It completed successfully.
    
- Approximately 1 GiB was trimmed from `/boot/efi`.
    
- Approximately 882 GiB was trimmed from `/`.
    
- `fstrim.timer` is enabled and schedules the maintenance task weekly.
    

**Assessment:** Healthy scheduled SSD maintenance, not a failed service.

### NetworkManager-wait-online

Investigated with:

```bash
systemctl status NetworkManager-wait-online.service
systemd-analyze critical-chain
```

Although it appeared high in `systemd-analyze blame`, it was not part of the critical chain leading to `graphical.target`.

**Lesson:** A service taking a long time in `systemd-analyze blame` does not automatically mean it is delaying the boot process.

---

## Critical Chain

Important findings:

```text
graphical.target @10.903s
└─power-profiles-daemon.service @10.857s +45ms
  └─multi-user.target @10.852s
    └─plymouth-quit-wait.service @4.018s +2.709s
      └─systemd-user-sessions.service @4.012s +4ms
        └─network.target @3.996s
          └─NetworkManager.service @3.573s +423ms
```

`plymouth-quit-wait.service` completed successfully and was not identified as a failure.

---

## Service Investigation: chrony

Checked:

```bash
systemctl status chrony
chronyc sources -v
chronyc tracking
```

### Findings

- `chrony.service` is loaded, enabled, and running.
    
- Multiple Canonical NTP sources were reachable.
    
- One source was marked `*`, indicating the current best source.
    
- Multiple sources were marked `+`, indicating usable combined sources.
    
- Reachability was `377`.
    
- System time was approximately 0.46 ms slow compared with NTP.
    
- Leap status was `Normal`.
    
- Nimbus was operating at NTP stratum 3.
    

**Assessment:** chrony is functioning correctly and Nimbus is synchronized with upstream NTP sources.

### Important Lesson

A service being:

```text
active (running)
```

only proves that its process is alive.

Application-specific tools should be used to verify that the service is actually performing its intended function.

---

## Controlled Service Troubleshooting

Used `cron.service` for a safe troubleshooting exercise.

### Healthy State

```bash
systemctl status cron
```

Cron was:

```text
active (running)
enabled
```

It was also executing scheduled jobs.

### Intentional Failure

Stopped the service:

```bash
sudo systemctl stop cron
```

Result:

```text
inactive (dead)
```

The journal showed:

```text
Stopping cron.service
cron.service: Deactivated successfully
Stopped cron.service
```

This demonstrated that the service was intentionally stopped rather than crashed.

### Recovery

Started the service:

```bash
sudo systemctl start cron
```

Verified:

```bash
systemctl status cron
systemctl is-active cron
systemctl --failed
```

Result:

- Cron returned to `active (running)`.
    
- No failed systemd units remained.
    

---

## Key Concepts Learned

### Service States

```text
active (running)
    Service is currently running.

inactive (dead)
    Service is not running. This does not automatically mean failure.

failed
    Service failed during startup or operation.

active (exited)
    A task-based/oneshot service completed successfully and exited.
```

### Enabled vs Active

```text
is-active
    Is the service running right now?

is-enabled
    Is the service configured to start automatically?
```

These are separate states and should not be inferred from one another.

---

## Troubleshooting Workflow

A practical systemd troubleshooting process:

```text
Something isn't working
        ↓
systemctl status <service>
        ↓
Determine current state
        ↓
journalctl -u <service> -b
        ↓
Read the evidence
        ↓
Form a hypothesis
        ↓
Make a controlled change
        ↓
Verify the result
        ↓
systemctl --failed
```

---

## Lab Takeaways

- systemd is the service and initialization manager used by Ubuntu.
    
- `systemctl` is used to inspect and manage systemd units.
    
- `journalctl` provides service and system logs.
    
- `systemd-analyze blame` identifies units that took significant startup time.
    
- `systemd-analyze critical-chain` identifies dependencies affecting the boot path.
    
- A slow service is not necessarily a failed service.
    
- `active (exited)` can indicate successful completion.
    
- `inactive (dead)` can be a normal state for oneshot services.
    
- Service status should be verified at both the systemd level and the application level.
    
- Troubleshooting should be evidence-driven rather than based on assumptions.
    

---

## Lab Status

**Lab 002 Complete**

Next focus:

**Linux Administration → Users, Groups, Permissions, and sudo**
