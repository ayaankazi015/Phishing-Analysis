# PHISH-001 · GitHub verification email

[One-page report (PDF)](PHISH-001.pdf) · [Case index](../)

**Finding — likely authentic GitHub notification.** The receiving server recorded an aligned pass for both SPF and DKIM. The headers leave one important question open. Did the recipient initiate the request?

## Message under review

| Field | Recorded value |
| --- | --- |
| Date | 20 December 2026 |
| Subject | [GitHub] Sudo email verification code |
| Display name | GitHub |
| From and Return-Path | `noreply@github.com` |
| Reply-To | Absent |
| Sending host | `gc-cus-02-az2-nat.smtp.github.com` |
| Sending IP | `40.78.162.197` |
| Receiving server | `mx.google.com` |

## Evidence and interpretation

Selected fields transcribed from the Gmail authentication results

```text
SPF    pass    smtp.mailfrom=noreply@github.com    client-ip=40.78.162.197
DKIM   pass    header.i=@github.com    header.s=pf2026
DMARC  pass    p=QUARANTINE    dis=NONE
```

1. **SPF passed.** Google recorded the sending IP as authorized for the envelope sender domain `github.com`. That domain matches the visible From domain.
2. **DKIM passed.** Google reported a valid signature with identity `@github.com` and selector `pf2026`. The case notes record the signing domain as `github.com`.
3. **DMARC passed.** Either aligned pass would have been sufficient. Both aligned here. The excerpt distinguishes the published policy (`p=QUARANTINE`) from the disposition for this message (`dis=NONE`).

The matching addresses and absent Reply-To are consistent with an automated notification. The receiver's authentication results provide stronger evidence than the display name alone.

## Decision

I found no indication of direct spoofing of `github.com` in the reviewed headers. If the code was unexpected, I would leave it unused and open GitHub directly to check account activity. A genuine notification can still result from an unauthorized request.

**Scope.** This review uses recorded header fields and a screenshot. It does not establish the safety of the body, links or attachments. The recipient address, Message-ID and original message are excluded from this public case.
