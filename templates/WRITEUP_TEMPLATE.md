# [Lab / Case name] — Write-up

> **Platform:** TryHackMe / Hack The Box / own lab · **Date:** YYYY-MM-DD · **Difficulty:** Easy / Medium / Hard
> **Focus:** e.g. network traffic analysis, Windows forensics, log analysis
> **Time spent:** ~X h

## 1. Context
What happened and what question I had to answer.
*Example: "An analyst flagged unusual outbound traffic from a workstation. Goal: find out whether data left the network, how, and what was taken."*

## 2. Data and tools
| Evidence | Description |
|---|---|
| `capture.pcap` | Network capture, ~X MB, YYYY-MM-DD HH:MM–HH:MM |
| `Security.evtx` | Windows Security log |

**Tools:** Wireshark, tshark, CyberChef, …

## 3. Investigation steps
Step by step, so someone else can repeat it. Commands and filters in code blocks, one screenshot per key finding.

### Step 1 — [what I checked]
```bash
tshark -r capture.pcap -q -z conv,tcp
```
What I saw and why it matters.

### Step 2 — [what I checked]
…

## 4. Findings
| # | Finding | Evidence | Confidence |
|---|---|---|---|
| 1 | | screenshot / packet # / log line | High / Medium / Low |

## 5. Indicators of compromise (IOC)
| Type | Value | Context |
|---|---|---|
| IP | `x.x.x.x` | C2 / exfiltration destination |
| Domain | `example[.]com` | DNS tunnelling |
| Hash (SHA-256) | `…` | Dropped file |

*Defang IOCs: `example[.]com`, `hxxp://`.*

## 6. MITRE ATT&CK mapping
| Tactic | Technique | ID | How it showed up |
|---|---|---|---|
| Exfiltration | Exfiltration Over Alternative Protocol | T1048 | |

## 7. Conclusion
- **What happened:** 2–3 sentences, in plain language.
- **Impact:** what was affected.
- **Recommendations:** how to detect or prevent it next time (detection rule, configuration, monitoring).

## 8. What I learned
- New tool or technique:
- What I would do differently:

---
*No lab flags or answers are published here — only the method and my own analysis.*
