# Netflix DNS Maintenance Report

Generated: `2026-12-19T05:26:29Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 193 |
| Pending | 2 |
| Suspect | 1 |
| Quarantine | 67 |
| Excluded | 105 |
| Expired | 113 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 176 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 17 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **193**
Average stability: **91.2%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_CERT_ERROR | 9 |
| TLS_ERROR | 5 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-global.netflix.com` | dead | `2026-08-21T17:49:18Z` | 365 | TLS_CERT_ERROR | 3.13.134.191, 3.143.109.83, 3.148.32.134 | 0.0 | 25 |
| `api-user.netflix.com` | dead | `2026-08-21T17:49:18Z` | 365 | TLS_CERT_ERROR | 3.13.134.191, 3.143.109.83, 3.148.32.134 | 0.0 | 25 |
| `api.netflix.com` | dead | `2026-08-21T17:49:18Z` | 365 | TLS_CERT_ERROR | 3.13.134.191, 3.143.109.83, 3.148.32.134 | 0.0 | 25 |
| `appboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_CERT_ERROR | 18.221.229.140, 3.129.196.255, 3.16.62.20 | 0.0 | 25 |
| `dse.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 25 |
| `internationalbenefits.netflix.com` | dead | `2026-08-21T11:46:08Z` | 366 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 25 |
| `microstrategy.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 25 |
| `microstrategydev.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 25 |
| `obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 366 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 25 |
| `raven.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 25 |
| `secure.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_CERT_ERROR | 45.57.90.1, 45.57.91.1 | 0.0 | 25 |
| `uiboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 367 | TLS_CERT_ERROR | 18.221.229.140, 3.129.196.255, 3.16.62.20 | 0.0 | 25 |
| `useast.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 366 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 25 |
| `uswest.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 366 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 25 |
| `venkman.cluster.eu-west-1.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 361 | TLS_CERT_ERROR | 18.119.26.28, 3.131.252.91, 3.131.81.23 | 0.0 | 25 |
| `venkman.cluster.us-east-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 361 | TLS_CERT_ERROR | 18.119.26.28, 18.217.99.125, 3.132.172.84 | 0.0 | 25 |
| `venkman.cluster.us-west-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 361 | TLS_CERT_ERROR | 18.119.26.28, 18.217.99.125, 3.132.172.84 | 0.0 | 25 |

## Discovery

Discovery state updated: `2026-12-19T05:26:29Z`

## Notes

- Public active DNS file: `Netflix_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
