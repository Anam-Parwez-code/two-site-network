# Test Table

Author: Anam Parwez

| # | Test | Expected | Actual | Status |
|---|---|---|---|---|
| 1 | HQ Staff to HQ-Server | Success | Success | Pass |
| 2 | HQ Guest to HQ-Server | Blocked | Blocked | Pass |
| 3 | HQ Guest to Web Server | Success | Success | Pass |
| 4 | HQ PC to BR PC | Success | Success | Pass |
| 5 | BR Staff to BR Guest | Success | Failed first; success after adding `echo-reply` rule to `GUEST-BR` | Fixed |
| 6 | BR Guest to BR Staff | Blocked | Blocked | Pass |
| 7 | HQ Staff to HQ Guest | Success | Success | Pass |
| 8 | HQ Guest to HQ Staff | Blocked | Blocked | Pass |
| 9 | HQ Staff SSH to HQ-R (10.1.10.1) | Success | Success | Pass |
| 10 | HQ Staff Telnet to HQ-R | Fail | Fail | Pass |
| 11 | HQ Guest SSH to 10.1.20.1 | Fail | Fail | Pass |
| 12 | HQ Guest SSH to 203.0.113.2 | Fail (VTY access-class) | Fail | Pass |
| 13 | BR Staff SSH to BR-R | Success | Success | Pass |
| 14 | Port security enabled (HQ-SW Fa0/1-4, BR-SW Fa0/1-2) | `show port-security` shows Enabled | Enabled | Pass |
| 15 | Unused ports shut down | `show interfaces status` shows disabled | Disabled | Pass |
| 16 | Second device on a secured port | Port `err-disabled` | `err-disabled` | Pass |

Useful verification commands: `show access-lists`, `show ip ssh`, `show port-security`, `show interfaces status`, `show ip dhcp binding`.
