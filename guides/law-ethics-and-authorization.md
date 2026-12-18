# Law, ethics and written authorization

Security testing without permission is not ethical hacking. It is unauthorized access, whatever the intention.

## The rule

**Test only systems you own, or systems whose owner has given you written permission for exactly what you will do.**
The permission names the system, the addresses, the dates and the techniques. If you cannot point to that sentence, do
not run the test.

## Why it matters in India

- The Information Technology Act, 2000 treats accessing a computer, network or data without the owner's permission, or
  damaging or disrupting it, as a civil wrong (section 43) and, when it is done dishonestly or fraudulently, as a crime
  (section 66). Meaning well is not a defence.
- The Digital Personal Data Protection Act, 2023 protects personal data. Seeing real people's data during a test, even
  by accident, creates duties for whoever holds it.
- Colleges, employers and internet providers have their own rules. Scanning the college network can break its
  acceptable-use policy even when no law is broken.

This is a plain-language summary for learners, not legal advice.

## What makes an authorization valid

| Element | Good | Not good enough |
|---|---|---|
| Who gives it | The owner of the system, or someone with authority to act for them | A friend who works there; a classmate |
| What | Exact addresses, host names or URLs | "Our website" |
| When | Dates and times | "Whenever you like" |
| How | Allowed and forbidden techniques | Nothing written down |
| Form | Written, dated, kept with your report | Said in a corridor |

For your own lab you are the owner, so you write the authorization to yourself. It still matters: it fixes the target,
stops scope creep and gives your report a clear boundary.

## Bug bounty programmes and disclosure

- Test a company's systems only inside a published programme (a bug bounty or a vulnerability disclosure policy), and
  only the assets and techniques it lists. Everything else is out of scope, even on the same domain.
- If you notice a problem by accident, do not probe further. Tell the organisation's security contact (many publish one
  at `/.well-known/security.txt`, RFC 9116), describe only what you saw, and stop.

## Ethics in this track

- Minimal proof: show that something is possible with the smallest harmless test, then stop.
- No denial of service, no password lists against real services, no social engineering of real people.
- Redact secrets and personal data in every screenshot and log.
- Leave the lab as you found it: restart the target (or roll back the VM snapshot) when you finish a session.
