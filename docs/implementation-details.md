# Implementation Details

## Tools Used

- Web browser configured to use a local proxy
- Interception proxy for traffic inspection
- Web server hosting a deliberately insecure test application

No custom exploit code was required.
The vulnerability arises purely from insecure configuration.

---

## Certificate Implementation

HTTPS was enabled using a **self-signed TLS certificate**.

This reflects common practices in:
- Internal environments
- Test and development systems
- Isolated lab setups

The certificate provides encryption but does not establish
a publicly trusted identity, which is acceptable within scope.

---

## Key Observation

The attack succeeds only when:
- Traffic is unencrypted
- Session cookies are exposed in plaintext

After HTTPS is enabled:
- Intercepted traffic becomes unreadable
- Session hijacking attempts fail
- No additional attack tooling is effective

---

## Defensive Validation

The effectiveness of the defense was verified by:
- Repeating the interception attempt post-mitigation
- Confirming that session cookies are no longer visible
- Observing encrypted payloads in interception tools

This validation step ensures that controls work as intended,
not just that they are configured.
