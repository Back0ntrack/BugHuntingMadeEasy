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

## AUTO-COMPLETION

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

#### Options

* `f/d`: Switch focus between findings and details.
* `a/r`: Accept or reject a secret. Rejected secrets are excluded from `titus report` by default.
* `c`: Add a comment to a secret.
* `o`: Open the source file.

## Rules&#x20;

The rules are strict regex with help of which the titus finds secrets.&#x20;

### Rule - 1:&#x20;

Let's create a simple rule to identify: `R0bensive` with minimum required things.

```yaml
rules:
  - name: Checking R0bensive string
  # Name => used in reports & can be any string.
    id: "rb.finder"
  # id => Globally Unique identifier for rule 
    base_score: 50
  # base score => risk score for a finding produced by that rule. 
    pattern: '(?i)\b(R0bensive)\b'
# (?i) ==> Ignores uppercase and lowercase differences. 
# \b ==> Makes a boundary before and after word. Will not detect R0bensive123,myR0bensive
# (<pattern>) ==> Parentheses creates a capture group which will capture <pattern>
```

<figure><img src="../../.gitbook/assets/image (2027).png" alt=""><figcaption></figcaption></figure>

### Capture Group

The next rule includes IP capturing with capture group name. The capture group matches and return exact things that it has captured :

```yaml
rules:
  - name: "IPv4 Address"
    id: "custom.ipv4.1"
    base_score: 10
    pattern: (?P<ip>\d{1,3}(\.\d{1,3}){3})
# ?P<ip> = ip is the name for capture group 
# \d{1,3} ==> matches one to three digits 
# \. ==> matches the dot
# \d{1,3}{3} => again match one to three digits three times. 
```

<figure><img src="../../.gitbook/assets/image (2028).png" alt=""><figcaption></figcaption></figure>

### Non-Capturing Group

Non-capturing group helps identify the secret and capturing group help extracts the actual secret. Let's understand with a rule:&#x20;

```yaml
rules:
  - name: "Generic Secret"
    id: "custom.secret.1"
    base_score: 20
    pattern: '(?i)\b(?:password|token|apikey)=(?P<secret>[a-zA-Z0-9]+)\b'
# (?:<pattern> ==> <pattern> enclosed in (?:....) is part of non-capturing group. 
# Non-capturing group:
  # Non-capturing group just tries to match and leave there. 
  #  It will matches for string like password/token/apikey
# Caputring group: 
# (<pattern>) ==> pattern enclosed in parentheses () is part of capturing group. 
# ?P<secret> ==> secret is the name of the capture group
# [a-zA-Z0-9] ==> Matches uppercase letter, lowercase letters and numbers 
# + ==> Matches one or more occurences  
```

<figure><img src="../../.gitbook/assets/image (2030).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2029).png" alt=""><figcaption></figcaption></figure>

### Pattern Requirement

**`pattern_requirements`** adds mandatory conditions that the captured value must satisfy.

```yaml
rules:
  - name: "Password Requirements"
    id: "custom.requirements.1"
    base_score: 30
    pattern: '(?i)\bpassword=(?P<secret>[a-zA-Z0-9]+)\b'
    pattern_requirements:
      min_digits: 1
```

<figure><img src="../../.gitbook/assets/image (2031).png" alt=""><figcaption></figcaption></figure>

#### Options available:&#x20;

* `min_digits: 2` — require at least two digits.
* `min_uppercase: 1` — require at least one uppercase letter.
* `min_lowercase: 1` — require at least one lowercase letter.
* `min_special_chars: 1` — require at least one special character.
* `special_chars: "!@#"` — count only `!`, `@`, or `#` as special characters. Use with `min_special_chars`.
* `ignore_if_contains: ["demo", "sample"]` — discard matches containing either word, regardless of case.

### Other things (No impact on findings)

* **Examples**: Pattern that should match. used for test cases. but have no impact in run time of titus.&#x20;
* **Negative examples**: Pattern that should not match. again used for test cases.&#x20;
* **References**: List links that explains the format or service the rule is for. For personal understanding&#x20;
* **Categories**: Labels the kind of thing a rule detects. For personal&#x20;



