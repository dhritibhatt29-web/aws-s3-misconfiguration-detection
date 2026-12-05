# AWS S3 Bucket Misconfiguration Detection

A beginner-friendly cloud security project built for the Labmentix Cybersecurity Training Program.
It finds misconfigured S3 buckets, checks what data is inside, rates the risk, and proves the fix with a re-scan.
Everything runs locally on LocalStack, so no real AWS account and no real data is used.

## What it does
- Creates 4 test buckets: 3 unsafe on purpose, 1 secure
- Detects public ACLs, wildcard bucket policies and a disabled public access block
- Scans file contents for emails, card numbers, SSNs, passwords and AWS keys
- Combines exposure and data sensitivity into a risk level (CRITICAL, LOW, INFO)
- Applies fixes and re-scans to compare before and after

## Results
| Bucket | Before | After |
|---|---|---|
| company-public-data | CRITICAL | LOW |
| company-hr-records | CRITICAL | LOW |
| company-app-logs | CRITICAL | LOW |
| company-secure-vault | INFO | INFO |

## Tech
Python 3, boto3 1.44.19, Docker Compose, LocalStack 4.14.0, Windows PowerShell

## How to run
1. `docker compose up -d`
2. `py -m pip install --user boto3`
3. Run the scripts in this order:
   `create_buckets.py`, `make_vulnerable.py`, `upload_fake_data.py`, `weaken_buckets.py`,
   `check_buckets.py`, `classify_data.py`, `risk_matrix.py`, `fix_buckets.py`, `check_buckets.py`, `risk_matrix_after.py`

## What I learned
- A scanner must read the real value of a setting, not just check that it exists
- LocalStack reports the public access block as ON by default, so I switched it off to simulate a real mistake
- Fixing permissions lowers the risk but does not remove sensitive data

## Challenges
LocalStack license error, blocked pip.exe, scanner false "OK", and Scout Suite not working with LocalStack.
See the full report in `/report` and screenshots in `/screenshots`.

## Disclaimer
All data in this project is fake. Use these scripts only on systems you own or have permission to test.

Author: Dhriti Bhatt | Trainer: Ganesh Kuche
