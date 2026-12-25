# Netflix DNS Maintenance Report

Generated: `2026-12-25T06:24:47Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 195 |
| Pending | 1 |
| Suspect | 15 |
| Quarantine | 71 |
| Excluded | 104 |
| Expired | 97 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 178 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 17 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **195**
Average stability: **91.3%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_CERT_ERROR | 9 |
| TLS_ERROR | 5 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-global.netflix.com` | dead | `2026-08-21T17:49:18Z` | 381 | TLS_CERT_ERROR | 100.28.105.134, 13.216.189.215, 3.13.134.191 | 0.0 | 31 |
| `api-user.netflix.com` | dead | `2026-08-21T17:49:18Z` | 381 | TLS_CERT_ERROR | 100.28.105.134, 13.216.189.215, 3.13.134.191 | 0.0 | 31 |
| `api.netflix.com` | dead | `2026-08-21T17:49:18Z` | 381 | TLS_CERT_ERROR | 100.28.105.134, 13.216.189.215, 3.13.134.191 | 0.0 | 31 |
| `appboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_CERT_ERROR | 100.28.13.17, 18.221.229.140, 3.129.196.255 | 0.0 | 31 |
| `dse.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_ERROR | 107.20.175.192, 18.236.7.30, 204.236.236.127 | 0.0 | 31 |
| `internationalbenefits.netflix.com` | dead | `2026-08-21T11:46:08Z` | 382 | TLS_ERROR | 107.20.175.192, 18.236.7.30, 204.236.236.127 | 0.0 | 31 |
| `microstrategy.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_ERROR | 107.20.175.192, 18.236.7.30, 204.236.236.127 | 0.0 | 31 |
| `microstrategydev.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_ERROR | 107.20.175.192, 18.236.7.30, 204.236.236.127 | 0.0 | 31 |
| `obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 382 | TIMEOUT | 35.168.152.188, 44.252.221.210, 44.253.81.170 | 0.0 | 31 |
| `raven.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_ERROR | 107.20.175.192, 18.236.7.30, 204.236.236.127 | 0.0 | 31 |
| `secure.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_CERT_ERROR | 45.57.90.1, 45.57.91.1 | 0.0 | 31 |
| `uiboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 383 | TLS_CERT_ERROR | 100.28.13.17, 18.221.229.140, 3.129.196.255 | 0.0 | 31 |
| `useast.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 382 | TIMEOUT | 35.168.152.188, 44.252.221.210, 44.253.81.170 | 0.0 | 31 |
| `uswest.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 382 | TIMEOUT | 35.168.152.188, 44.252.221.210, 44.253.81.170 | 0.0 | 31 |
| `venkman.cluster.eu-west-1.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 377 | TLS_CERT_ERROR | 18.119.26.28, 18.221.239.141, 3.131.250.78 | 0.0 | 31 |
| `venkman.cluster.us-east-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 377 | TLS_CERT_ERROR | 18.119.26.28, 18.217.99.125, 3.132.172.84 | 0.0 | 31 |
| `venkman.cluster.us-west-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 377 | TLS_CERT_ERROR | 18.209.154.243, 18.217.99.125, 18.221.239.141 | 0.0 | 31 |

## Discovery

Discovery state updated: `2026-12-25T06:24:47Z`

## Notes

- Public active DNS file: `Netflix_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
