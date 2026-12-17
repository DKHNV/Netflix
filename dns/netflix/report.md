# Netflix DNS Maintenance Report

Generated: `2026-12-17T06:05:40Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 191 |
| Pending | 2 |
| Suspect | 1 |
| Quarantine | 67 |
| Excluded | 102 |
| Expired | 115 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 174 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 17 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **191**
Average stability: **91.1%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| MULTIPLE | 1 |
| TIMEOUT | 3 |
| TLS_CERT_ERROR | 8 |
| TLS_ERROR | 5 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-global.netflix.com` | dead | `2026-08-21T17:49:18Z` | 359 | MULTIPLE | 100.28.105.134, 13.216.189.215, 98.85.45.78 | 0.0 | 22 |
| `api-user.netflix.com` | dead | `2026-08-21T17:49:18Z` | 359 | TLS_CERT_ERROR | 100.28.105.134, 13.216.189.215, 98.85.45.78 | 0.0 | 22 |
| `api.netflix.com` | dead | `2026-08-21T17:49:18Z` | 359 | TLS_CERT_ERROR | 100.28.105.134, 13.216.189.215, 98.85.45.78 | 0.0 | 22 |
| `appboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_CERT_ERROR | 100.28.13.17, 52.206.20.66, 54.224.145.4 | 0.0 | 22 |
| `dse.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 22 |
| `internationalbenefits.netflix.com` | dead | `2026-08-21T11:46:08Z` | 360 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 22 |
| `microstrategy.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 22 |
| `microstrategydev.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 22 |
| `obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 360 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 22 |
| `raven.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_ERROR | 107.20.175.192, 204.236.236.127, 50.17.247.9 | 0.0 | 22 |
| `secure.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_CERT_ERROR | 45.57.90.1, 45.57.91.1 | 0.0 | 22 |
| `uiboot.netflix.com` | dead | `2026-08-21T08:09:29Z` | 361 | TLS_CERT_ERROR | 100.28.13.17, 52.206.20.66, 54.224.145.4 | 0.0 | 22 |
| `useast.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 360 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 22 |
| `uswest.obiwan.netflix.com` | dead | `2026-08-21T11:46:08Z` | 360 | TIMEOUT | 35.168.152.188, 54.209.43.49, 98.85.207.205 | 0.0 | 22 |
| `venkman.cluster.eu-west-1.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 355 | TLS_CERT_ERROR | 107.22.243.248, 18.209.154.243, 35.168.39.97 | 0.0 | 22 |
| `venkman.cluster.us-east-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 355 | TLS_CERT_ERROR | 107.22.243.248, 18.209.154.243, 3.234.191.246 | 0.0 | 22 |
| `venkman.cluster.us-west-2.prod.cloud.netflix.com` | dead | `2026-08-22T17:40:12Z` | 355 | TLS_CERT_ERROR | 107.22.243.248, 35.168.39.97, 54.92.208.132 | 0.0 | 22 |

## Discovery

Discovery state updated: `2026-12-17T06:05:40Z`

## Notes

- Public active DNS file: `Netflix_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
