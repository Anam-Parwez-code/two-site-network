# Troubleshooting Log

Author: Anam Parwez

## 1. BR Staff could not ping BR Guest

- **Symptom:** Ping from BR Staff to BR Guest timed out. All other tests passed.
- **Cause:** ACL `GUEST-BR` is stateless. It is applied inbound on the Guest sub-interface, so the Guest reply to the Staff ping matched `deny ip 10.2.20.0/24 -> 10.0.0.0/8` and was dropped.
- **Fix:** Added a rule before the deny line:
  `15 permit icmp 10.2.20.0 0.0.0.255 10.2.10.0 0.0.0.255 echo-reply`
- **Result:** Staff to Guest works; Guest to Staff stays blocked (Guest's own request is an echo, not an echo-reply). The same rule was added to `GUEST-HQ`.

## 2. SSH from Guest: router's other IP addresses

- **Observation:** The Guest ACL denies `10.0.0.0/8`, which covers the router's internal addresses. The router's ISP-side address (203.0.113.2) is outside that range, so the ACL does not cover it.
- **Fix:** Restricted SSH on the VTY lines instead:
  `ip access-list standard SSH-ADMIN` (permit the Staff subnet) and `access-class SSH-ADMIN in` under `line vty 0 4`.
- **Result:** SSH works only from the Staff network, to any router address.

## 3. Stray DHCP exclusion on BR-R

- **Observation:** `show running-config` on BR-R contained `ip dhcp excluded-address 10.20.10.1 10.2.20.9`, a typo.
- **Fix:** Removed it with `no ip dhcp excluded-address 10.20.10.1 10.2.20.9`. The correct exclusions remain.

## 4. Locked out of HQ-R (forgotten enable secret)

- **Symptom:** `% Bad secrets` and user mode only.
- **Fix:** Password recovery (config register `0x2142`, load startup-config, set a new `enable secret`, config register back to `0x2102`, save).
- **Lesson:** Test the password right after setting it, and save the configuration.

## 5. Command and tooling notes

- Packet Tracer does not support `terminal length 0`; press Space at `--More--`.
- `show vlan brief` and `show interfaces status` are switch commands, not router commands.
