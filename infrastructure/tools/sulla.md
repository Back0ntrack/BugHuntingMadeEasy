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

## Discover Shares&#x20;

**Flags:** _`--discovery-only`_ or _`-do`_

{% code overflow="wrap" %}
```bash
sulla -d <domain> -u <user> -p <password> --discovery-only 
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_10-33-19.png" alt=""><figcaption></figcaption></figure>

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
sulla -h <target machine> -s <specific share> -u <user> -p <password>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_11-27-47.png" alt=""><figcaption></figcaption></figure>

### 2. File Based  (`-tf`)

{% code overflow="wrap" expandable="true" %}
```bash
sulla -tf <tfile> -u <user> -p <password> 
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_11-31-44.png" alt=""><figcaption></figcaption></figure>

## Filtering&#x20;

### 1. Exclude Directories&#x20;

**Flags:** _`--exclude-directories`_ or  _`-xd`_

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> --u <username> -p <password> --exclude-directories '<directory>'
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_12-14-46.png" alt=""><figcaption></figcaption></figure>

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
sulla -h <target> -s <share name> -u <username> -p <password> --no-default-exclusions 
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2045).png" alt=""><figcaption></figcaption></figure>

### 3. Extraction from binary files&#x20;

_`--extract`_ will extract readable text and content from supported non-plain-text files, allowing Sulla to scan their contents for sensitive information.

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> -u <user> -p <password> --extract
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_18-19-05.png" alt=""><figcaption></figcaption></figure>

### 4. Other Filters

1. _`--exclude-extensions`_ **or** _`-xe`_**:** Excludes specified file extensions from scanning. Used in [#debug](sulla.md#debug "mention")
2. _`--exclude-shares`_ **or** _`-xs`_**:** Excludes specified file shares from scanning.

## Scan Depth&#x20;

### 1. Quick Mode

{% hint style="info" %}
_By default, Sulla runs in Quick Mode, scanning only high-value files, with a scan depth of 5, a time limit of 15 minutes per share, and a maximum of 200 files per directory._
{% endhint %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_16-15-49.png" alt=""><figcaption></figcaption></figure>

### 2. No Limits (`--full`)

{% hint style="danger" %}
_Still, the maximum file size remains 5 MB, and the maximum scan time per share remains 45 minutes._
{% endhint %}

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> -u <user> -p <pass> --full 
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_16-48-38.png" alt=""><figcaption></figcaption></figure>

### 3. Custom

**Flags:**&#x20;

* _`--max-scan-size`_ **or** _`-ms`_ **:** Max file size to scan in MB. (default: 5, 0 = no limit)
* _`--max-depth`_ **or** _`-md`_ **:** Max directory recursion depth (default: 0 = unlimited in full mode)
* _`--max-share-time`_ **or** _`-mst`_ **:** Max time per share in minutes (default: 45, 0 = indefinite)
* _`--max-files-per-dir`_ **or** _`-mf`_ **:** Max files to scan per directory (default: 0 = unlimited)

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_16-59-20.png" alt=""><figcaption></figcaption></figure>

### Quick V/s Full

<table data-search="false"><thead><tr><th>Restriction</th><th>Quick Mode</th><th>With --full</th></tr></thead><tbody><tr><td>File allowlist</td><td>Enabled</td><td>Disabled</td></tr><tr><td><code>--max-depth</code></td><td>5</td><td>0 (unlimited)</td></tr><tr><td><code>--max-share-time</code></td><td>15 minutes</td><td>45 minutes</td></tr><tr><td><code>--max-files-per-dir</code></td><td>200</td><td>0 (unlimited)</td></tr><tr><td><code>--max-scan-size</code></td><td>5 MB</td><td>5 MB (unchanged)</td></tr><tr><td>Default exclusions</td><td>Enabled</td><td>Enabled</td></tr></tbody></table>

## Using Custom Rules&#x20;

Refer to [custom rules](titus.md#custom-rules) for detail.&#x20;

**Flags used:**&#x20;

1. _`--custom-rules-only`_ **or** _`-cro`_  **(Requires flag no. 2)**
2. _`--custom-rules`_ **or** _`-cr`_&#x20;

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -u <user> -p <password> -cro -cr ./<rule_file.yaml>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-23_19-05-16.png" alt=""><figcaption></figcaption></figure>

## Performance&#x20;

<table><thead><tr><th width="162.199951171875">Flag</th><th width="423.2000732421875">Description</th><th>Default Value</th></tr></thead><tbody><tr><td><code>--share-workers</code>, <code>-jt</code></td><td>Number of shares processed concurrently (parallel share workers).</td><td><code>60</code></td></tr><tr><td><code>--file-workers</code>,  <code>-jf</code></td><td>Number of files scanned concurrently per share (parallel file scanners).</td><td><code>2</code></td></tr><tr><td><code>--max-memory</code>,      <code>-mm</code></td><td>Soft cap on file-buffer memory (in MB) across all shares combined. Set to <code>0</code> for unlimited memory usage.</td><td><code>2048</code> (2 GB)</td></tr></tbody></table>

## Extract Everything (Domain Wide Full Scan)

{% code overflow="wrap" expandable="true" %}
```bash
sulla -d <domain> -u <user> -p <password> --full --no-default-exclusions -mst 0 -ms 0 -o ./full-scan-results
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-25-28.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_15-41-04.png" alt=""><figcaption></figcaption></figure>

## Output Handling

### 1. Save to txt&#x20;

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> -u <user> -p <pass> -o ./<output dir>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-32-43.png" alt=""><figcaption></figcaption></figure>

### 2. Specific Output Format

**Available formats:** _`txt`, `json`, `jsonl`, `sarif`, `capability-sdk`_

{% code overflow="wrap" expandable="true" %}
```bash
sulla -h <target> -s <share> -u <user> -p <pass> -o ./<output dir> -of <output format>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-38-26.png" alt=""><figcaption></figcaption></figure>

{% tabs %}
{% tab title="First Tab" %}
<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-39-04.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="JSONL" %}
<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-39-26.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="sarif" %}
<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-40-37.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="text" %}
<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-42-07.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Capability SDK" %}
`capability-sdk` **can only be used in Discovery Mode.**&#x20;

**Scan:**&#x20;

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-48-35.png" alt=""><figcaption></figcaption></figure>

**Output:**&#x20;

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-53-12.png" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

| Format           | What it produces                                              | When to use it                                                      |
| ---------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| `txt`            | Human-readable text report.                                   | Reading scan results manually.                                      |
| `json`           | Structured JSON report containing findings and their details. | Custom scripts, parsing, and automation.                            |
| `jsonl`          | JSON Lines: one JSON object per line.                         | Log ingestion, streaming, and processing large results.             |
| `sarif`          | Standardized security findings report (SARIF 2.1.0).          | Integrating with GitHub Advanced Security and other security tools. |
| `capability-sdk` | JSON in the Capability SDK `capmodel` wire format.            | Integrating discovery results with Praetorian's Capability SDK.     |

### 3. Verbose Output&#x20;

* _`-v`_ or _`--verbose`_ : Show per-share progress (connections, scan lifecycle)

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-55-54.png" alt=""><figcaption></figcaption></figure>

### 4. Debug&#x20;

* _`-de`_ or _`--debug`_: Show per-file diagnostics (skipped files, errors, chunking)

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_17-57-15.png" alt=""><figcaption></figcaption></figure>

## SOCKS5 Pivoting with Sulla

<figure><img src="../../.gitbook/assets/image (2044).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" expandable="true" %}
```bash
sulla --socks5 <proxy> -d <domain> -dc <dc ip> -u <user> -p <pass> -dns <generally dc ip>
```
{% endcode %}

<figure><img src="../../.gitbook/assets/Screenshot_2026-12-24_18-50-05.png" alt=""><figcaption></figcaption></figure>
