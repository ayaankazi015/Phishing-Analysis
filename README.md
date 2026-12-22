# Phishing Analysis

I investigate suspicious emails by comparing the sender a reader sees with the identities the receiving mail server authenticated. Each case records the evidence, the decision it supports, and what still needs checking.

## Case index

| Case | Investigation | Finding | Report |
| --- | --- | --- | --- |
| [PHISH-001](PHISH-001/) | GitHub verification email | Sender authentication passed. The reason for the request remains unknown. | [PDF](PHISH-001/PHISH-001.pdf) |

## Why start with a verification email?

A real service can send a genuine email in response to an unexpected account action. This case establishes a baseline for future comparisons with spoofed messages. It shows how a sender can pass every authentication check while the recipient still has a reason to investigate.

## Planned investigations

- **PHISH-002** — Sender spoofing and domain alignment
- **PHISH-003** — Credential phishing and misleading links
- **PHISH-004** — Suspicious attachment triage

[Ayaan Kazi](https://github.com/ayaankazi015)
