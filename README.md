# Snapchat Username Checker

Fork/adaptation of [stoyo19/snapchat-checker](https://github.com/stoyo19/snapchat-checker).

Checks whether a Snapchat username is already taken or has no public profile.

## Prerequisites
- Python 3
- `pip`

## Usage — Linux / macOS

```bash
mkdir snapchat-checker
cd snapchat-checker
git clone https://github.com/mundane-0/snapchat-checker.git

# Create the virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r checker/requirements.txt

# Create or edit the username list file (one username per line)
nano downloads/usernames.txt

# Launch (downloads public proxies, 50 threads):
./run.sh

# Or manually:
.venv/bin/python checker/main.py --download-proxies -t 50 --show-invalid
```

## Usage — Windows

```cmd
mkdir snapchat-checker
cd snapchat-checker
git clone https://github.com/mundane-0/snapchat-checker.git

# Create the virtual environment and install dependencies
python -m venv .venv
.venv\Scripts\activate
pip install -r checker/requirements.txt

REM Create or edit the username list file (one username per line)
notepad downloads\usernames.txt

# Launch:
start.bat

# Or manually:
.venv\Scripts\python checker/main.py --download-proxies -t 50 --show-invalid
```

The `.bat` files are Windows-only. On Linux/macOS, use `run.sh` or run `checker/main.py` directly.

## Choosing which lists to check
Run the checker without the `-f` option: it scans your `Downloads` folder, lists all `.txt` files found, and asks you to pick one by index (e.g. `0`, `1`, or `all`).

## Main options
- `-f/--file` : username list file or folder (default: scans `~/Downloads`)
- `-o/--output` : output file (default `data/output/no_profile.txt`)
- `-t/--threads` : number of threads (default 20)
- `--timeout` : timeout in seconds (default 12)
- `--delay` : delay in seconds between checks (default 0)
- `--download-proxies` : download/refresh `downloads/proxy.txt`
- `--proxy-file` : proxy file (default `downloads/proxy.txt`)
- `--no-proxies` : disable proxies
- `--show-taken / --show-invalid / --show-errors` : show detailed categories
- `--limit N` : only check the first N usernames


## Proxy sources
Proxies are downloaded automatically when you pass `--download-proxies` (merged from public lists by: proxifly, FusionProxies, proxy-free, jetkai, proxmint, hookzof, clarketm, proxyscrape, monosans, TheSpeedX, mmpx12, roosterkid, vakhov, sunny9577, zloi-user). You get working proxies out of the box — no manual setup needed.

## Result
Usernames with no public profile are written to `data/output/no_profile.txt`.

> Note: Snapchat heavily rate-limits connections from a single IP. In case of errors (403), reduce threads (`-t 1`) and add a delay (`--delay 1`), or use proxies. `NO PROFILE` simply means no public profile was found. Always verify in-app before concluding.
