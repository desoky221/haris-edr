# Haris: a Small EDR (Endpoint Detection and Response)

University project, Selected Topics in Information Security, by a team of four students. Haris (حارس) is Arabic for guard.

An agent watches the programs on a computer. When it finds a blocked program, it freezes it, saves the proof, kills it and cuts the computer off the network. The security team sees everything on a website. The main idea is the order: **save the proof before you kill.**

![An incident, step by step](images/incident.png)

<p>
  <img src="images/overview.png" width="49%" alt="Overview">
  <img src="images/report.png" width="49%" alt="Incident report">
</p>

## Measured in our test machine
| What | Result |
|---|---|
| Program starts until it is noticed | 0.21 s (median of 10 runs) |
| Noticed until it is killed, with the proof saved | 11 ms |
| Noticed until the network is cut | 34 ms |
| False alarms in 10 minutes of normal work | 0 |
| Agent when nothing happens | 0.7% of one CPU core, 36 MB of memory |

We used a harmless test program, never real malware. The whole demo also runs without internet, and we tested that with the network switched off.

## What it does

- **Agent (Linux):** checks programs twice a second against a blocklist and behaviour rules, and keeps working when the server is off
- **Website:** incidents, process tree, evidence, blocklist for all computers, printable report
- **Security of the website:** three roles, lockout, optional two-step login, CSRF protection, a log that shows if an old line was changed
- **Agent to server:** HTTPS, the agent trusts only our certificate, and each agent has its own token

## Limits

- It can miss a program that lives for less than half a second
- It saves the details of the process, not a full memory dump
- Cutting the network works on Linux only

## My part
I set up the project and built the server, the website, the agent and the tests (59 automated tests).

## Tech stack
Python · Flask · SQLite · psutil · nftables · systemd · VirtualBox
