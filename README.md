# dig-mxptr

> [!NOTE]
> The repository name is historical. The current script does **not** query MX or PTR records. It analyzes successful Postfix deliveries and reports the most frequent sender or recipient domains.

## Current functionality

`dig-mxptr.sh` reads `/var/log/mail.log*`, including rotated gzip files, correlates Postfix queue-manager sender records with successful SMTP/LMTP deliveries and prints a top-100 domain report.

Available modes:

- `in` — most frequent sender domains
- `out` — most frequent recipient domains

## Requirements

- Linux with Bash
- Postfix logs in `/var/log/mail.log*`
- `awk`, `sort`, `head`, `ls` and `zcat`
- Permission to read mail logs

## Usage

```bash
git clone https://github.com/Anton-Babaskin/dig-mxptr.git
cd dig-mxptr
chmod +x dig-mxptr.sh

sudo ./dig-mxptr.sh in
sudo ./dig-mxptr.sh out
```

## Project boundary

For broader Postfix log analytics, including routes, relays, volume and failure analysis, use [mail_analyzer.sh](https://github.com/Anton-Babaskin/mail_analyzer.sh).

Future work should make one explicit decision:

1. keep this repository as a small domain-report tool and rename it accordingly; or
2. implement the MX/PTR lookup behavior promised by the current repository name.

Until that decision is made, this README documents the code as it actually exists.
