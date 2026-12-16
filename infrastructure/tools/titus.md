# Titus

Titus => Secret Scanner in code, files and git with help of predefined rules.

## Installation

```bash
git clone https://github.com/praetorian-inc/titus
cd titus
make build
cp ./dist/titus /usr/bin/titus
```

### Syntax

```bash
titus [commands] [options]
```

### Available Commands

```bash
Available Commands:
  analyze     Analyze a credential on demand — detect type, validate, score, and enumerate resources
  completion  Generate the autocompletion script for the specified shell
  enum        Enumerate remote services for secrets
  explore     Interactively explore scan results
  help        Help about any command
  report      Generate a report from scan results
  rules       Manage detection rules
  scan        Scan a target for secrets
  serve       Run as streaming server for Burp extension integration
  version     Show version information
```

## COMPLETION

<mark style="color:$tint;">Enable completion for your</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">**current Bash session**</mark><mark style="color:$tint;">. Allows us to use</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">`tab`</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">to identify the commands.</mark>&#x20;

```bash
source <(titus completion zsh)
```

<figure><img src="../../.gitbook/assets/image (2022).png" alt=""><figcaption></figcaption></figure>

### Other Shells

* `fish`: Generate the autocompletion script for fish
* `powershell`: Generate the autocompletion script for powershell
* `zsh`: Generate the autocompletion script for zsh

## SCAN

### -  Local Mounted Share

```bash
titus scan /mnt/client-share --extract=all --output ./share-result.ds
```

<figure><img src="../../.gitbook/assets/image (2014).png" alt=""><figcaption></figcaption></figure>

### - Docker Image&#x20;

```bash
titus scan --docker vulnerables/web-dvwa:latest --output ./dvwa_results.ds
```

<figure><img src="../../.gitbook/assets/image (2017).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
_You must add `--token $GITHUB_TOKEN` in order to **access private repositories and get higher GitHub API rate limits**._
{% endhint %}

### - Git

```bash
titus scan --git https://github.com/BonJarber/SecretsTest --output ./demo_git_results.ds
```

<figure><img src="../../.gitbook/assets/image (2018).png" alt=""><figcaption></figcaption></figure>

### - Parsing Specific Files&#x20;

**Options available**: `xlsx`, `docx`, `pdf`, `zip` or `all`

```bash
titus scan ~/machines --extract zip --output ./specific_files_parsing.ds
```

<figure><img src="../../.gitbook/assets/image (2023).png" alt=""><figcaption></figcaption></figure>

<mark style="color:$danger;">**Note: The default Titus rules do not detect secrets when the spreadsheet follows the structure of the first table below.**</mark>

<figure><img src="../../.gitbook/assets/image (2026).png" alt=""><figcaption></figcaption></figure>

### Useful Search Options&#x20;

* `--rules <path>`: Will use only custom rules present at specified path.&#x20;
* `--validate`: Validate detected secrets against their source APIs.&#x20;

## ENUM

### &#x20;- GitHub

```bash
titus enum github BonJarber/SecretsTest --output ./github_direct.ds
```

<figure><img src="../../.gitbook/assets/image (2021).png" alt=""><figcaption></figcaption></figure>

### - GitLab&#x20;

```bash
titus enum gitlab [namespace/project] --output gitlab_results.ds
```

<figure><img src="../../.gitbook/assets/image (2020).png" alt=""><figcaption></figcaption></figure>

### Other Options Available

* `confluence`: Scan a Confluence instance for secrets
* `discord`: Scan Discord servers for secrets
* `gdrive`: Scan Google Drive for secrets
* `jira`: Scan a Jira instance for secrets
* `linear`: Scan a Linear workspace for secrets
* `microsoft`: Scan Microsoft 365 services for secrets
* `notion`: Scan a Notion workspace for secrets
* `servicenow`: Scan a ServiceNow instance for secrets
* `slack`: Scan a Slack workspace for secrets
* `trello`: Scan Trello boards for secrets
* `zendesk`: Scan a Zendesk instance for secrets

## Analyze

Used to validate secrets against `aws`, `github` and `gitlab`.&#x20;

```bash
titus analyze --file <credential file> --type [aws/github/gitlab] 
```

<figure><img src="../../.gitbook/assets/image (2025).png" alt=""><figcaption></figcaption></figure>

## Result View

### - Report

* raw view of the findings.&#x20;

```bash
titus report --datastore <location where you stored>
```

<figure><img src="../../.gitbook/assets/image (2015).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
_Note: Secrets marked as rejected using the `explore` command will not appear in the above results. Use `--show-rejected` to view them._
{% endhint %}

### - Explore&#x20;

```bash
titus explore --datastore ./share-result.ds
```

<figure><img src="../../.gitbook/assets/image (2016).png" alt=""><figcaption></figcaption></figure>

#### Options in interactive GUI of Explore

* `f/d`: Switch focus between findings and details.
* `a/r`: Accept or reject a secret. Rejected secrets are excluded from `titus report` by default.
* `c`: Add a comment to a secret.
* `o`: Open the source file.
