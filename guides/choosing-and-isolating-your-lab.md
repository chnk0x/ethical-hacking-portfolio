# Choosing and isolating your lab

A lab is safe when three things are true: **you own everything in it**, **nothing in it can be reached from outside your
computer**, and **nothing you do in it can reach anything else**. This guide helps you pick a target and prove all three.

## Pick a target

| Option | What it is | Setup time | You need | Good for |
|---|---|---|---|---|
| A. EdVyro practice target (in this pack) | Vidyanta Notice Board: a small Node.js app with weaknesses planted on purpose | 10 minutes | Node.js 20 or newer | All four tasks of this track; reviewers know it well |
| B. OWASP Juice Shop | OWASP's official deliberately insecure web shop | 15 to 30 minutes | Docker Desktop (or Node.js) | Extra practice: it has many graded challenges |
| C. DVWA in a virtual machine | Damn Vulnerable Web Application on a Linux VM | 1 to 2 hours | VirtualBox or VMware, 4 GB free RAM | Learning VM networks and snapshots |

Option A is enough for every task. B and C are fine too, but then reviewers cannot compare your findings with a known
list, so your evidence must be extra clear.

## Option A: the practice target

```bash
cd practice-target
npm install
npm start          # Vidyanta Notice Board (practice target) on http://localhost:4871
```

`server.js` binds to `127.0.0.1` on purpose. Do not change that line, and do not run the target inside a container or VM
that forwards the port.

## Option B: Juice Shop in Docker, bound to your own computer only

```bash
docker run --rm --name juice-shop -p 127.0.0.1:3001:3000 bkimminich/juice-shop
```

The `127.0.0.1:` part matters. `-p 3001:3000` without it publishes the port on every network interface of your computer,
and on Linux Docker's own firewall rules can bypass `ufw`. Check with `docker ps`: the PORTS column must show
`127.0.0.1:3001->3000/tcp`.

## Option C: DVWA in a VM on a host-only network

1. Give the VM **one** network adapter set to **Host-only** (VirtualBox) or **Host-only / Private** (VMware). No NAT or
   Bridged adapter while you test. If you need NAT to install packages, switch it off again before testing.
2. Install DVWA from its official repository and follow its setup page.
3. Take a snapshot called `clean-baseline` before your first test.
4. The VM's address is in the host-only range (VirtualBox uses 192.168.56.0/24 by default). That network exists only
   between your computer and the VM. Put the exact address in your rules of engagement.

## Layers of isolation

| Layer | What it stops | How to check |
|---|---|---|
| Bind to loopback (127.0.0.1) | Anyone on your Wi-Fi reaching the target | `node scripts/check-isolation.js 4871` |
| No port publishing or forwarding | Docker or the VM exposing it anyway | `docker ps`; the VM's network settings |
| Host firewall on | Other services on your computer being reached | Windows: `Get-NetFirewallProfile \| Select Name,Enabled`; Linux: `sudo ufw status`; macOS: System Settings, Network, Firewall |
| A separate browser profile for testing | Your real cookies and saved passwords mixing with the lab | A profile called "Lab" with no sync, no saved passwords and no extensions |
| Proxy on loopback only | OWASP ZAP or Burp accepting traffic from other machines | ZAP: Tools, Options, Network, Local Servers/Proxies: `localhost` |
| No real data | Real people being affected | Lab accounts and fictional data only |

## Prove it

With the target running:

```bash
node scripts/check-isolation.js 4871
```

It connects to the port on 127.0.0.1 (it should answer) and on each of your computer's own network addresses (they should
not). It never contacts another computer. Save the output as `evidence/isolation-check.txt`.

Then the phone test: on your phone, on the same Wi-Fi, open `http://<your computer's address>:4871`. It must fail to load.
Find the address with `ipconfig` (Windows) or `ip addr` (Linux); you may redact it in your evidence.

Record what is listening:

| System | Command | What you want to see |
|---|---|---|
| Windows | `netstat -ano \| findstr :4871` | `TCP 127.0.0.1:4871 ... LISTENING`, not `0.0.0.0:4871` |
| Linux | `ss -tlnp \| grep 4871` | `127.0.0.1:4871` |
| macOS | `lsof -nP -iTCP:4871 -sTCP:LISTEN` | `127.0.0.1:4871 (LISTEN)` |

## Baseline snapshot (optional extension)

After `npm install` and before your first test, record exactly what you are testing:

```bash
node scripts/baseline.js save practice-target      # writes baseline.json: a SHA-256 for every file
node scripts/baseline.js verify practice-target    # later: lists every file that changed
```

With a VM, take a snapshot instead. A baseline proves which version your findings apply to and shows whether any file
changed between test sessions. The practice target keeps its data in memory, so restarting it (Ctrl+C, then `npm start`)
resets every notice, comment and profile; restore a changed file from the zip.

## Never

- Point a tool at an address that is not in your rules of engagement: not the college network, not your office, not a
  friend's site, not "just one quick scan" of a public server.
- Leave the lab running and reachable when you are not using it.
- Use your real accounts or passwords in the lab.
