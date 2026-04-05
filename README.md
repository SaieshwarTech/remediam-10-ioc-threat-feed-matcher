# 10 - IOC Threat Feed Matcher

## Overview

Matches local indicators of compromise against a threat feed for quick defensive triage.

## Tech Stack

- Python 3
- Linux command-line tools

## Folder Structure

- `src/main.py`: Starter entrypoint
- `data/`: Input files
- `output/`: Generated reports
- `tests/`: Future test cases

## Run Steps

1. Go to this project folder.

```bash
cd projects/10-ioc-threat-feed-matcher
```

2. (Optional) create and activate a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Run the project.

```bash
python3 src/main.py --iocs data/local_iocs.txt --feed data/sample_feed.txt
```

4. Check generated files inside `output/`.

## Example Command

```bash
python3 src/main.py --iocs data/local_iocs.txt --feed data/sample_feed.txt
```

## Safety Note

Use this project only on systems, networks, and domains you own or are authorized to test.
