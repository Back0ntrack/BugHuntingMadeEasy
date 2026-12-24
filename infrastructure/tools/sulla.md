# Sulla

**Sulla ⇒** Command line tool to scan SMB shares for sensitive data using Titus.&#x20;

## Installation&#x20;

{% code overflow="wrap" %}
```bash
wget -O sulla https://github.com/praetorian-inc/Sulla/releases/latest/download/sulla-linux-amd64
chmod u+x ./sulla
cp ./sulla /usr/bin/sulla
```
{% endcode %}

## Help & Usage

{% code overflow="wrap" expandable="true" %}
```bash
└─$ sulla -h 
flag needs an argument: -h
Usage: sulla [options]

A tool to mount SMB shares and scan for secrets using Titus

Target Selection (choose one):
  -d <domain> -u -p         Auto-discover DC and scan all accessible AD shares
  --domain-controller, -dc  Explicitly specify domain controller (optional)
  --target-file, -tf        File with targets (CSV: host,share or UNC: \\host\share)
  -host, -h                 Target IP address or hostname  }  Required together
  -share, -s                SMB share name                  }  if not using discovery/-tf

Authentication:
  -username, -u       Username for authentication (required for discovery)
  -password, -p       Password for authentication (required for discovery)
  -domain, -d         Domain for authentication (required for discovery, e.g., corp.local)

Discovery Options (auto-negotiated by default: LDAPS+CB → LDAPS → LDAP):
  --ldaps             Force LDAPS only (skip plain LDAP fallback)
  --channel-binding   Require NTLMv2 with RFC 5929 channel binding; no simple-bind fallback
  --dns-server, -dns  Custom DNS server IP for DC discovery and hostname resolution
  --socks5, --socks   Route all traffic (SMB, LDAP, DNS) through a SOCKS5 proxy
                      Format: [user:pass@]host:port (e.g. 127.0.0.1:1080)
                      For domain discovery, add -dns <internal-ip> (tunnels DNS
                      through the proxy) or name a DC with -dc <host>
  --discovery-only, -do  Discovery only: output shares in UNC format, skip scanning
  --no-dfs              Disable DFS namespace awareness (skip DFS deduplication)

Filtering (supports regex patterns):
  --show-default-exclusions             Show all default exclusions and exit
  --no-default-exclusions       Disable all default exclusions (scan everything)
  --exclude-extensions, -xe     Additional file extensions to exclude (comma-separated)
  --exclude-directories, -xd    Additional directories to exclude (comma-separated)
  --exclude-shares, -xs         Share names to exclude during discovery (comma-separated)

Custom Rules (one Titus rule per YAML file):
  --custom-rules, -cr           Custom rule files or directories, added to built-ins (comma-separated)
  --custom-rules-only, -cro     Scan with ONLY the custom rules (requires --custom-rules)

Output:
  -o <path>           Single target: output file (default: <host>_<share>.txt)
                      Batch mode: output directory (must exist)
  --output-format, -of  Output formats to save (comma-separated: txt,json,jsonl,sarif,capability-sdk)
                        Default: txt. Requires -o flag.
  --zip, -z           Zip all txt/json output files and delete originals. Requires -o flag.
  -v, --verbose       Show per-share progress (connections, scan lifecycle)
  -de, --debug        Show per-file diagnostics (skipped files, errors, chunking)

Scanning:
  --extract, -x            Extract and scan text from binary files (docx, xlsx, pdf, etc.)
  --full, -f               Full scan: disable quick-mode (default is quick: high-value files only, depth 5, 15 min/share, 200 files/dir)
  --max-scan-size, -ms     Max file size to scan in MB (default: 5, 0 = no limit)
  --max-depth, -md         Max directory recursion depth (default: 0 = unlimited)
  --max-share-time, -mst   Max time per share in minutes (default: 45, 0 = indefinite)
  --max-files-per-dir, -mf Max files to scan per directory (default: 0 = unlimited)

Concurrency:
  --share-workers, -jt  Parallel share workers (default: 60)
  --file-workers, -jf   Parallel file scanners per share (default: 4 = NumCPU)
  --max-memory, -mm     Soft cap on file-buffer memory in MB across all shares (default: 2048, 0 = unbounded)

Built-in Exclusions (enabled by default):
  Shares:
    ^IPC\$$, ^print\$$, ^ADMIN\$$
  File Extensions:
    exe, dll, so, dylib, bin, app, sys, drv, zip, tar, gz, tar.gz, bz2, xz, 7z, rar, iso, dmg, jpg, jpeg, png, gif, bmp, ico, svg, webp, mp3, mp4, avi, mov, mkv, flv, wmv, wav, flac, doc, xls, ppt, docx, xlsx, pptx, pdf, pyc, pyo, class, o, obj, a, lib, db, sqlite, sqlite3, mdb, accdb, ttf, otf, woff, woff2, eot, dat, pak, cab, msi, deb, rpm
  Directories:
    Program Files, Program Files (x86), Windows, System32, SysWOW64, WinSxS, $Recycle.Bin, ProgramData, System, Library, Applications, proc, sys, dev, boot, node_modules, .git, __pycache__, vendor

Examples:
  # Auto-discover DC and scan all accessible shares in domain
  sulla -u admin -p secret123 -d corp.local

  # Same as above, with explicit DC (skips auto-discovery)
  sulla -dc dc01.corp.local -u admin -p secret123 -d corp.local

  # Auto-discovery with custom DNS server
  sulla -u admin -p secret123 -d corp.local -dns 10.0.0.1

  # Discovery with output to directory
  sulla -u admin -p secret123 -d corp.local -o ./results/

  # Discovery only (no scanning), output UNC paths to stdout
  sulla -u admin -p secret123 -d corp.local -do

  # Single target scan
  sulla -h 192.168.1.100 -s public

  # Batch scan from target file
  sulla -tf targets.txt -u admin -p secret123 -d corp.local

Target file format (one per line):
  192.168.1.10,share1       # CSV format
  \\fileserver\backup$      # UNC path

```
{% endcode %}

## Lab Setup

### Machines Setup

<figure><img src="../../.gitbook/assets/image (2042).png" alt=""><figcaption></figcaption></figure>

### Share Inventory&#x20;

<figure><img src="../../.gitbook/assets/image (2043).png" alt=""><figcaption></figcaption></figure>

## Identify Shares&#x20;

**Flags:** _`--discovery-only`_ or _`-do`_

{% code overflow="wrap" %}
```bash
sulla -d <domain> -u <user> -p <password> --discovery-only 
```
{% endcode %}



{% hint style="info" %}
_The `--discovery-only` option can only be used during domain-wide discovery._
{% endhint %}

## Specific Share Scanning&#x20;

### 1. Single Share (`-s`)

{% hint style="info" %}
_Note that the `-h` and `-s` flags must always be used together._
{% endhint %}

{% code overflow="wrap" %}
```bash
sulla -h <target machine> -s <specific share> -d <domain> -u <user> -p <password>
```
{% endcode %}



### 2. File Based  (`-tf`)

{% code overflow="wrap" expandable="true" %}
```bash
sulla -tf <tfile> -u <user> -p <password> 
```
{% endcode %}



## Filtering&#x20;

### 1. Exclude Directories&#x20;

**Flags:** _`--exclude-directories`_ or  _`-xd`_

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> --u <username> -p <password> --exclude-directories '<directory>'
```
{% endcode %}



### 2. Default Exclusions&#x20;

**Default exclusions** ⇒ Includes files that are by default excluded during scans.&#x20;

#### View Default exclusions&#x20;

{% code overflow="wrap" expandable="true" %}
```bash
sulla --show-default-exclusions
```
{% endcode %}

{% code overflow="wrap" expandable="true" %}
```wasm
Default Excluded Shares (regex patterns):
  ^IPC\$$
  ^print\$$
  ^ADMIN\$$

Default Excluded Extensions:
  exe
  dll
  so
  dylib
  bin
  app
  sys
  drv
  zip
  tar
  gz
  tar.gz
  bz2
  xz
  7z
  rar
  iso
  dmg
  jpg
  jpeg
  png
  gif
  bmp
  ico
  svg
  webp
  mp3
  mp4
  avi
  mov
  mkv
  flv
  wmv
  wav
  flac
  doc
  xls
  ppt
  docx
  xlsx
  pptx
  pdf
  pyc
  pyo
  class
  o
  obj
  a
  lib
  db
  sqlite
  sqlite3
  mdb
  accdb
  ttf
  otf
  woff
  woff2
  eot
  dat
  pak
  cab
  msi
  deb
  rpm

Default Excluded Directories:
  Program Files
  Program Files (x86)
  Windows
  System32
  SysWOW64
  WinSxS
  $Recycle.Bin
  ProgramData
  System
  Library
  Applications
  proc
  sys
  dev
  boot
  node_modules
  .git
  __pycache__
  vendor

```
{% endcode %}

#### Exclude Default Exclusions

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share name> -d <domain> -u <username> -p <password> --no-default-exclusions 
```
{% endcode %}



### 3. Other Filters

1. _`--exclude-extensions`_ **or** _`-xe`_**:** Excludes specified file extensions from scanning.
2. _`--exclude-shares`_ **or** _`-xs`_**:** Excludes specified file shares from scanning.



## Using Custom Rules&#x20;

Refer to [custom rules](titus.md#custom-rules) for detail.&#x20;

**Flags used:**&#x20;

1. _`--custom-rules-only`_ **or** _`-cro`_  **(Requires flag 2)**
2. _`--custom-rules`_ **or** _`-cr`_&#x20;

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -u <user> -p <password> -cro -cr ./<rule_file.yaml>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-23_19-05-16.png" alt=""><figcaption></figcaption></figure>
