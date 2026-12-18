# How to submit Task 1

1. Create one GitHub repository (or one shared folder) for the whole Ethical Hacking track. Tasks 2 to 4 add to it.
2. Add these files:
   - `rules-of-engagement.pdf`: from `templates/rules-of-engagement.docx`, signed and dated before your first test;
   - `lab-topology.png` or `.svg`: your diagram (start from `diagrams/lab-topology-template.mmd` if you like);
   - `lab-record.xlsx`: Lab inventory, Isolation checks and Session log filled in;
   - `evidence/isolation-check.txt`: the output of `node scripts/check-isolation.js 4871`;
   - `evidence/listening-ports.txt`: the netstat, ss or lsof output;
   - `evidence/phone-test.png`: the failed page on your phone (address redacted if you like);
   - optional: `baseline.json` from `scripts/baseline.js`.
3. Write a short `README.md`: which lab option you chose, how to start it, and where each file is.
4. Check: no real names except yours, no passwords, no addresses except 127.0.0.1, your host-only range or the
   documentation examples.
5. Submit one public or view-only link.
