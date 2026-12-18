# Example: rules of engagement for a Juice Shop lab

A complete example for a different lab (OWASP Juice Shop in Docker), written by a fictional learner. Yours describes your
own lab and target.

**Tester:** Kavya Menon (fictional) | **Owner:** Kavya Menon: own laptop, own container | **Version:** 1.0, 2 December 2026

## 1. Target

| Target | Version | Address | Owner |
|---|---|---|---|
| OWASP Juice Shop | Docker image `bkimminich/juice-shop`, digest recorded with `docker images --digests` | `http://127.0.0.1:3001` | Me |

## 2. Lab and isolation

| Control | Set-up | Checked by |
|---|---|---|
| Loopback only | `docker run --rm -p 127.0.0.1:3001:3000 bkimminich/juice-shop` | `docker ps` shows `127.0.0.1:3001->3000/tcp`; `check-isolation.js 3001`: all PASS; phone test fails to load |
| Host firewall | Windows Defender Firewall on for all profiles | `Get-NetFirewallProfile` output saved |
| Browser | Firefox profile "Lab": no sync, no saved passwords, no extensions | Screenshot of `about:profiles` |
| Proxy | OWASP ZAP on `localhost:8080` | ZAP options screenshot |

## 3. Allowed

| Technique | Allowed? | Limits |
|---|---|---|
| Browsing, page source, developer tools | Yes | |
| curl requests | Yes | `http://127.0.0.1:3001` only |
| nmap | Yes | `nmap -sV -p 3001 127.0.0.1` only |
| ZAP spider and passive scan | Yes | Context limited to `http://127.0.0.1:3001` |
| ZAP active scan | Yes | Single pages, inside the window |
| Lab accounts | Yes | Fake details, `@example.com` addresses |

## 4. Never

- Any address other than `127.0.0.1:3001`, including Juice Shop's public demo site.
- Automated password guessing; denial of service; anything that sends email or messages.
- Real names, emails, passwords or card numbers (Juice Shop asks for some: I use fake ones).

## 5. Data and evidence

Evidence lives in `evidence/`, named after the finding. Cookies and tokens are cut to their first and last four
characters. All lab data is deleted with the container when the course ends.

## 6. Stop conditions

I stop at once and write it in the session log if a request goes to any other host (the ZAP history shows it), a tool
offers to send email, real personal data appears, or the laptop becomes unstable. I restart only when I understand why.

## 7. Window

2 to 9 December 2026, 18:00 to 21:00 IST.

## 8. Sign-off

"I will test only the target above, with the techniques allowed above, and I will stop when a stop condition is met."
Kavya Menon, 2 December 2026.
