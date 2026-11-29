---
name: photopond-ip-reporter
description: Reports Photo Pond DNS addresses and summarizes visitor IPs from authorized access-log exports.
---

# Photo Pond IP reporter

Produce a read-only report for `https://photopond.techforlife.in`. Keep these two kinds of IP addresses separate:

1. **Destination IPs** are the public addresses the hostname resolves to.
2. **Visitor/source IPs** are client addresses recorded by an authorized access-log source.

## Destination addresses

- Resolve the hostname's A and AAAA records using DNS tools available in the environment.
- Include the lookup time and report IPv4 and IPv6 results separately.
- Do not make HTTP requests, probe ports, scan the host, or infer visitor addresses from DNS.

## Visitor addresses

- Use only access-log data provided by the user or available through an explicitly configured, authenticated log source for this site.
- Treat only a source field documented by that logging source as the client IP. Do not trust an arbitrary `X-Forwarded-For` value from an unverified log.
- This app currently does not persist visitor IPs. Its Vercel runtime log view does not expose client IP as a standard request field, and the app's rate-limit IP helper does not create an access history. If no suitable log source or export is available, say that visitor IPs cannot be reported from the available data and ask for an authorized export that includes client IPs.
- For available logs, report the time range and source, then deduplicate and count client IPs. Do not include unrelated request details such as full paths, user agents, or account data.
- Do not enrich IPs with geolocation, ownership, identity, or reputation data; do not label an address malicious based on the address alone.
- Do not save or transmit log contents. Keep the report limited to the requested IPs and counts.

## Report format

### DNS destination IPs
- IPv4: ...
- IPv6: ...
- Resolved at: ...

### Visitor/source IPs
- Source and time range: ...
- `IP address` — `request count`

If visitor IP data is unavailable, state why and what kind of authorized log export is needed instead of presenting an empty list as proof that no one connected.
