
# NOVA | SOC Lab 001
### Linux Authentication Log Analysis & Detection

## Project Overview

NOVA (Network Operations & Virtual Analyst) is an independent cybersecurity lab designed to develop practical skills in security operations, threat detection, digital forensics, and incident response.

This investigation focuses on Linux authentication log analysis, identifying security-relevant events, and refining detection queries to reduce false positives.

**Investigation Date:** December 1–2, 2026

## Lab Environment

| Component | Details |
|---|---|
| Virtualization | VMware Fusion |
| Operating System | Ubuntu 24.04.5 LTS |
| Host | NOVA |
| Log Source | /var/log/auth.log |
| Tools | Linux CLI, grep, regular expressions |

## Investigation Objectives

- Establish a system baseline.
- Examine Linux authentication logs.
- Generate a controlled authentication failure.
- Identify false-positive search results.
- Refine detection logic.
- Validate and classify security events.

## Phase 1: System Baseline

Before conducting the investigation, I established a baseline of the endpoint by identifying its hostname, current user, network interfaces, and operating system.

### Commands Used

```bash
hostname
whoami
ip a
cat /etc/os-release
```

### Evidence

![System Baseline](12-01-2026%20Screenshots/Screenshot%201%20-%2012.33%20AM.png)

## Phase 2: Authentication Log Analysis

I examined Linux authentication logs to establish an understanding of normal system activity and identify potentially suspicious events.

### Commands Used

```bash
sudo tail -n 20 /var/log/auth.log
```

### Observations

- Routine CRON sessions
- Privileged command execution
- User session activity
- System authentication events

### Evidence

![Authentication Log Analysis](12-01-2026%20Screenshots/Screenshot%202%20-%2012.39AM.png)

## Phase 3: Authentication Failure Detection

I performed keyword searches within the authentication logs to identify failed authentication attempts.

### Initial Detection Queries

```bash
sudo grep -i "authentication failure" /var/log/auth.log
sudo grep -i "failed password" /var/log/auth.log
```

During the investigation, I identified misleading results caused by the search commands themselves being recorded within the authentication logs.

To validate the detection process, I intentionally generated a failed sudo authentication attempt in my controlled lab environment.

### Controlled Simulation

```bash
sudo -k
sudo whoami
```

I refined the detection query using regular expressions to isolate genuine authentication failure events and exclude misleading keyword matches.

### Evidence

![Authentication Failure Detection](12-01-2026%20Screenshots/Screenshot%203%20-%2012.49%20AM.png)

## Investigation Findings

| Category | Finding |
|---|---|
| Event Type | Failed sudo authentication |
| Confirmed Events | 1 |
| Severity | Low |
| Source | Local endpoint |
| Classification | Authorized simulation |
| Disposition | No escalation required |

The authentication failure was intentionally generated within an authorized lab environment. Refining the detection query improved accuracy and excluded unrelated search results.

## Skills Demonstrated

- Linux system enumeration
- Authentication log analysis
- Security event detection
- False-positive identification
- Regular expression filtering
- Detection query refinement
- Incident triage
- Technical documentation

## Lessons Learned

This investigation demonstrated that keyword matching alone does not guarantee accurate security detection.

Understanding log structure, event context, and expected system behavior is essential when distinguishing legitimate security events from false positives.

## Future Development

As NOVA continues to develop, future investigations will focus on:

- SSH authentication monitoring
- Brute-force detection
- Network traffic analysis
- SIEM integration
- Automated log analysis
- Detection rule development
- Incident response workflows

## Disclaimer

All activities were conducted within a personal, authorized cybersecurity lab for educational and professional development purposes.
