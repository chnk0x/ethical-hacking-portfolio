# Ethical Hacking Track: Task 1, Legal Scope and Isolated Lab

**Author:** Chanuka Nuwan
**Date:** 18 December 2026

## 1. What this submission is

An isolated practice lab and written rules of engagement. I test only systems I own. My target is the EdVyro practice target **Vidyanta Notice Board 0.4.0**, running on my own Kali Linux virtual machine and reachable only at `http://127.0.0.1:4871`.

## 2. Lab option I chose

**Option A: the EdVyro practice target** (a small Node.js app with weaknesses planted on purpose).

| Part | Detail |
|---|---|
| Target | Vidyanta Notice Board 0.4.0, `http://127.0.0.1:4871` |
| Host OS | Kali GNU/Linux Rolling 2026.3, VMware virtual machine |
| VM network adapter | VMware Host-only (it was Bridged during the phone test) |
| Node.js | v24.22.2 |
| Browser | Mozilla Firefox 140.15.0esr, separate profile "Lab" |
| Proxy | OWASP ZAP on `127.0.0.1:8080` (localhost only) |
| Firewall | ufw enabled |

## 3. How to start it

```bash
cd practice-target
npm install
npm test        # 10 smoke tests must pass
npm start       # starts on http://127.0.0.1:4871 (Ctrl+C to stop)
```

`server.js` binds to `127.0.0.1` on purpose. I did not change that line, and I do not publish or forward the port.

## 4. How I proved the lab is isolated

1. **Loopback only:** `ss -tlnp | grep 4871` shows the target listening on `127.0.0.1:4871` and nowhere else.
2. **Not reachable on other addresses:** `node scripts/check-isolation.js 4871` answers on loopback and fails on every other address of the machine.
3. **Phone test:** a phone on the same Wi-Fi could not open the page.
4. **VM network:** the adapter is Host-only, with no Bridged or NAT adapter during testing.
5. **Firewall, browser, data:** ufw is on, tests use the Firefox profile "Lab" (no sync, no saved passwords, no extensions), and only fictional lab accounts are used.
6. **Baseline:** `node scripts/baseline.js save practice-target` was run after `npm install` and before any testing.

## 5. Scope summary (full version in the PDF)

- **Target:** only `http://127.0.0.1:4871`.
- **Allowed:** browsing and developer tools, curl to the target, `nmap -sV -p 4871 127.0.0.1`, ZAP spider and passive scan, limited ZAP active scan, the lab accounts, reading the source code.
- **Never:** any other address or host, real accounts or data, denial of service, automated password guessing with word lists, other people's systems (college, office, friends, public sites).
- **Stop conditions:** a request leaves `127.0.0.1`, a tool offers to scan a range or send messages, real personal data appears, the target becomes reachable from another device, or the computer becomes unstable.

## 6. Where each file is

| File | What it is |
|---|---|
| `README.md` | This explanation |
| `rules-of-engagement.pdf` | Target, allowed techniques, never-allowed list, stop conditions, testing window; signed and dated before testing |
| `lab-topology.png` | Lab diagram showing the isolation boundary |
| `lab-record.html` | Lab inventory, the 11 isolation checks, session log and summary |
| `baseline.json` | SHA-256 of every file after `npm install` (optional upgrade) |
| `evidence/isolation-check.txt` | Output of `check-isolation.js 4871` |
| `evidence/listening-ports.txt` and `.png` | `ss -tlnp` output for port 4871 |
| `evidence/phone-test.png` | Phone failing to open the target |
| `evidence/firewall-status.txt` | `ufw status verbose` |
| `evidence/browser-profile.png` | Firefox `about:profiles` showing the "Lab" profile |
| `practice-target/`, `scripts/` | Supplied by EdVyro, unchanged |

## 7. Data and privacy

All data is fictional. The repository contains no real names except mine, no real passwords, and no addresses except `127.0.0.1`.
