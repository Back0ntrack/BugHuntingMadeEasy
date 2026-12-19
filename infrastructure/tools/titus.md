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

<mark style="color:$tint;">Enable completion for your</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">**current zsh session**</mark><mark style="color:$tint;">. Allows us to use</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">`tab`</mark> <mark style="color:$tint;"></mark><mark style="color:$tint;">to identify the commands.</mark>&#x20;

```bash
source <(titus completion zsh)
```

<figure><img src="../../.gitbook/assets/image (2022).png" alt=""><figcaption></figcaption></figure>

### Other Shells

* `fish`: Generate the autocompletion script for fish
* `powershell`: Generate the autocompletion script for powershell
* `zsh`: Generate the autocompletion script for zsh

## SCAN

### -  Local Mounted Share (SMB/NFS Downloaded Folders)

```bash
titus scan /mnt/client-share --extract=all --output ./share-result.ds
```

<figure><img src="../../.gitbook/assets/image (2014).png" alt=""><figcaption></figcaption></figure>

### - Docker Image&#x20;

```bash
titus scan --docker vulnerables/web-dvwa:latest --output ./dvwa_results.ds
```

<figure><img src="../../.gitbook/assets/image (2017).png" alt=""><figcaption></figcaption></figure>

### - Git

{% hint style="info" %}
_You must add `--token $GITHUB_TOKEN` in order to **access private repositories and get higher GitHub API rate limits**._
{% endhint %}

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

## Custom Rules&#x20;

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

### Multi-line Coverage&#x20;

{% code overflow="wrap" %}
```yaml
rules:
  - name: Jenkins Setup Password
    id: abhi.jenkins.1
    base_score: 50
    pattern: |
      (?x)(?m)
      Please\ use\ the\ following\ password\ to\ proceed\ to\ installation:
      (?: \n\n | \r\n\r\n )
      ([a-f0-9]{30,36})$
    #(?x) => ignores the literal spaces and newlines in the pattern, so you can lay it out on several lines. Because of that, a space you actually want to match must be written \ , which is why the label has \  between every word.
    #(?m) => makes $ match at the end of every line. Without it, $ only matches at the very end of the whole file.
    
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2037).png" alt=""><figcaption></figcaption></figure>

### The Dotall&#x20;

{% code overflow="wrap" %}
```yaml
rules:
  - name: Multiline Lab Private Key
    id: custom.lab.private-key
    pattern: '(?s)-----BEGIN LAB PRIVATE KEY-----(.{1,2048}?)-----END LAB PRIVATE KEY-----'
    base_score: 90
  # ?s => The (?s) flag allows the dot (.) to match newline characters, enabling the rule to capture the multiline private key content between the BEGIN and END markers.
  # Note: 
    #.{1,2048} - Greedy: matches as many characters as possible
    #.{1,2048}? - lazy: matches as few characters as possible
    # This prevents the rule from unnecessary capturing content across multiple private keys. 
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2038).png" alt=""><figcaption></figcaption></figure>

### Custom Excel Scan&#x20;

{% code overflow="wrap" %}
```yaml
rules:
  - name: EXCEL User and Password Columns
    id: sheet.usrpass
    base_score: 15
    pattern: |-
      (?xi)
      (?P<header>
        (?:
          \b (?: user(?:name|id)? | login | uname | account | email ) \b
          (?: [\s,|;:]+ [^\s,|;:]+ ){0,2}?
          [\s,|;:]+
          \b (?: pass(?:word|wd|code)? | pwd | secret ) \b
        |
          \b (?: pass(?:word|wd|code)? | pwd | secret ) \b
          (?: [\s,|;:]+ [^\s,|;:]+ ){0,2}?
          [\s,|;:]+
          \b (?: user(?:name|id)? | login | uname | account | email ) \b
        )
      )
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2041).png" alt=""><figcaption></figcaption></figure>

Note that we need to match the column headers in the Excel file, as there is no alternative approach when usernames and passwords are stored in separate columns.

### List available rules&#x20;

```bash
titus rules list
```

{% code expandable="true" %}
```bash

  ______ ____ ______ __  __ _____
 /_  __//  _//_  __// / / // ___/
  / /   / /   / /  / / / / \__ \
 / /  _/ /   / /  / /_/ / ___/ /
/_/  /___/  /_/   \____/ /____/
 There's always something.
 Praetorian Security, Inc.

ID                                  Name                                                         Categories
--                                  ----                                                         ----------
np.adafruit.1                       Adafruit IO Key                                              api (+1)
np.adobe.1                          Adobe OAuth Client Secret                                    api (+1)
np.age.1                            Age Recipient (X25519 public key)                            identifier
np.age.2                            Age Identity (X22519 secret key)                             secret
kingfisher.ai21studio.1             AI21 Studio API Key                                          
kingfisher.airbrake.1               Airbrake User Key                                            
kingfisher.airtable.1               Airtable Personal Access Token                               api (+1)
kingfisher.airtable.2               Airtable OAuth Token                                         
kingfisher.aiven.1                  Aiven API Key                                                
kingfisher.alchemy.1                Alchemy API Key                                              
kingfisher.algolia.1                Algolia Admin API Key                                        
kingfisher.algolia.2                Algolia Application ID                                       
kingfisher.alibabacloud.1           Alibaba Access Key ID                                        
kingfisher.alibabacloud.2           Alibaba Access Key Secret                                    
np.amplitude.1                      Amplitude API Key                                            api (+1)
np.ansible.1                        Ansible Vault Encrypted Secret                               secret (+2)
np.anthropic.1                      Anthropic API Key                                            api (+1)
kingfisher.anypoint.1               Anypoint API Key                                             
kingfisher.apify.1                  Apify API Token                                              
kingfisher.apollo.1                 Apollo API Key                                               
np.appcenter.1                      Visual Studio App Center API Token                           api (+1)
np.artifactory.1                    Artifactory API Key                                          api (+2)
kingfisher.asana.1                  Asana Client ID                                              
kingfisher.asana.2                  Asana Client Secret                                          
kingfisher.asana.3                  Asana OAuth / Personal Access Token                          api (+2)
kingfisher.assemblyai.1             AssemblyAI API Key                                           
np.atlassian.1                      Atlassian Cloud API Token                                    api (+1)
np.auth0.1                          Auth0 Application Credentials                                api (+2)
kingfisher.authress.1               Authress Service Client Access Key                           
np.aws.1                            AWS API Key                                                  api (+1)
np.aws.2                            AWS Secret Access Key                                        api (+2)
np.aws.3                            AWS Account ID                                               api (+2)
np.aws.4                            AWS Session Token                                            api (+2)
np.aws.5                            Amazon MWS Auth Token                                        api
np.s3.1                             AWS S3 Bucket                                                api (+1)
np.s3.2                             AWS S3 Bucket                                                api (+1)
np.arn.1                            Amazon Resource Name                                         api (+1)
np.appsync.1                        AWS AppSync API Key                                          api (+1)
np.aws.6                            AWS API Credentials                                          api (+2)
np.azure.6                          Azure Notification Hub Access Key                            api (+2)
np.azure.1                          Azure Connection String                                      api (+2)
np.azure.2                          Azure App Configuration Connection String                    api (+2)
np.azure.3                          Azure DevOps Personal Access Token                           api (+2)
np.azure.4                          Azure DevOps Personal Access Token                           api (+1)
np.azure.5                          Azure API Management Subscription Key                        api (+1)
np.azure.9                          Azure Cognitive Services Host                                api (+1)
np.azure.7                          Azure AD Client Secret                                       api (+1)
np.azure.8                          Azure Service Principal Credentials                          api (+1)
kingfisher.azure.devops.1           Azure DevOps Organization                                    
kingfisher.azure.devops.2           Azure DevOps Personal Access Token                           
kingfisher.azureopenai.1            Azure OpenAI API Key                                         
kingfisher.azureopenai.2            Azure OpenAI API Key (Extended Format)                       
kingfisher.azureopenai.host.1       Azure OpenAI Host                                            
kingfisher.azuresearch.key.1        Azure Search Query Key                                       
kingfisher.azuresearch.url.1        Azure Search URL                                             
kingfisher.azurestorage.1a          Azure Storage Account Name (Connection String)               
kingfisher.azurestorage.1b          Azure Storage Account Name (Blob Endpoint)                   
kingfisher.azurestorage.1c          Azure Storage Account Name (Label)                           
kingfisher.azurestorage.2           Azure Storage Account Key                                    
kingfisher.baremetrics.1            Baremetrics API Key                                          
kingfisher.baseten.1                Baseten API Key                                              
kingfisher.beamer.1                 Beamer API token                                             
np.bitbucket.1                      Bitbucket App Password                                       api (+1)
kingfisher.bitly.1                  Bitly Access Token                                           
np.blynk.1                          Blynk Device Access Token                                    api (+1)
np.blynk.2                          Blynk Organization Access Token                              api (+1)
np.blynk.3                          Blynk Organization Access Token                              api (+1)
np.blynk.8                          Blynk Organization Client Credentials                        api (+1)
np.blynk.9                          Blynk Organization Client Credentials                        api (+1)
np.branchio.1                       Branch.io Live Key                                           api (+1)
np.branchio.2                       Branch.io Test Key                                           api (+2)
np.browserstack.1                   BrowserStack Access Key                                      api (+1)
kingfisher.buildkite.1              Buildkite API Key                                            
np.calendly.1                       Calendly Personal Access Token                               api (+1)
kingfisher.cerebras.1               Cerebras AI API Key                                          
kingfisher.circleci.1               CircleCI API Personal Access Token                           
kingfisher.circleci.2               CircleCI API Project Token                                   
kingfisher.cisco.1                  Cisco Enable Password                                        secret
kingfisher.cisco.2                  SNMP Read-Write Community String                             secret
kingfisher.cisco.3                  Cisco PAC Key                                                secret
kingfisher.cisco.4                  Network Config NVRAM Indicator                               identifier
kingfisher.ciscomeraki.1            Cisco Meraki API Key                                         
kingfisher.clarifai.1               Clarifai API Key                                             
kingfisher.clay.1                   Clay API Key                                                 
kingfisher.clearbit.1               Clearbit API Key                                             
kingfisher.clickhouse.1             ClickHouse Cloud Secret Key                                  
kingfisher.clickhouse.2             ClickHouse Cloud Key ID                                      
kingfisher.clojars.1                Clojars Username                                             
kingfisher.clojars.2                Clojars API Token                                            
kingfisher.cloudflare.1             Cloudflare API Token                                         
kingfisher.cloudflare.2             Cloudflare CA Key                                            
kingfisher.cloudinary.1             Cloudinary URL Credential                                    api (+1)
kingfisher.cloudsight.1             CloudSight API Key                                           
kingfisher.codacy.1                 Codacy API Key                                               
np.codeclimate.1                    CodeClimate Reporter ID                                      api (+2)
kingfisher.codecov.1                Codecov Access Token                                         
kingfisher.coderabbit.1             CodeRabbit API Key                                           
kingfisher.cohere.1                 Cohere API Key                                               
kingfisher.coinbase.1               Coinbase Access Token                                        
kingfisher.coinbase.2               Coinbase CDP API Key (ECDSA)                                 
kingfisher.coinbase.3               Coinbase CDP API Key (Ed25519)                               
kingfisher.confluent.1              Confluent Client ID                                          
kingfisher.confluent.2              Confluent API Secret                                         
kingfisher.confluent.3              Confluent API Secret - Updated Format                        
kingfisher.contentful.1             Contentful Delivery API Token                                api (+1)
kingfisher.contentful.2             Contentful Personal Access Token                             api (+1)
kingfisher.coveralls.1              Coveralls Repo Identifier                                    
kingfisher.coveralls.2              Coveralls Personal API Token                                 
kingfisher.coze.1                   Coze Personal Access Token                                   
np.cratesio.1                       crates.io API Key                                            api (+1)
kingfisher.credentials.1            Credentials in a URL                                         generic
kingfisher.curl.1                   Curl Basic Authentication Credentials                        generic
kingfisher.curl.2                   Curl Header Authentication                                   generic
kingfisher.cursor.1                 Cursor Integrations (User) API Key                           
kingfisher.customerio.1             Customer.io Tracking API Key                                 
kingfisher.customerio.2             Customer.io App API Key                                      
np.cypress.1                        Cypress Record Key                                           api (+1)
np.databricks.1                     Databricks Personal Access Token                             api (+1)
kingfisher.datadog.1                Datadog Site Domain                                          
kingfisher.datadog.2                Datadog API Key                                              
kingfisher.datadog.3                Datadog Application Key                                      
kingfisher.datadog.4                Datadog RUM Client Token                                     
kingfisher.datagov.1                Data.gov API Key                                             
kingfisher.dbconn.php.1             PHP Database Connection with Credentials                     fuzzy (+2)
kingfisher.dbconn.php.2             PHP PostgreSQL Connection with Credentials                   fuzzy (+2)
kingfisher.dbconn.python.1          Python Database Connection with Credentials                  fuzzy (+2)
kingfisher.dbconn.python.2          Python Database Connection with DSN String                   fuzzy (+2)
kingfisher.dbconn.perl.1            Perl DBI Connection with Credentials                         fuzzy (+2)
kingfisher.dbconn.ruby.1            Ruby DBI Connection with Credentials                         fuzzy (+2)
kingfisher.dbconn.csharp.1          C# Database Connection Object with Password                  fuzzy (+2)
kingfisher.deepgram.1               Deepgram API Key                                             
kingfisher.deepseek.1               DeepSeek API Key                                             
kingfisher.definednetworking.1      Defined Networking API Token                                 
np.delighted.1                      Delighted API Key                                            api (+1)
np.dtrack.1                         Dependency-Track API Key                                     api (+1)
np.deviantart.1                     DeviantArt Access Token                                      api (+1)
kingfisher.deviantart.1             DeviantArt OAuth Client Secret                               api (+1)
kingfisher.diffbot.1                Diffbot API Key                                              
np.digitalocean.1                   DigitalOcean Application Access Token                        api (+1)
np.digitalocean.2                   DigitalOcean Personal Access Token                           api (+1)
np.digitalocean.3                   DigitalOcean Refresh Token                                   api (+1)
kingfisher.discord.1                Discord Webhook URL                                          api (+1)
kingfisher.discord.2                Discord Bot Token                                            api
kingfisher.discord.3                Discord Bot ID                                               identifier
kingfisher.disqus.1                 Disqus API Key                                               
np.django.1                         Django Secret Key                                            fuzzy (+1)
kingfisher.docker.1                 Docker Registry Credentials (auths JSON)                     
np.dockerhub.1                      Docker Hub Personal Access Token                             api (+1)
np.doppler.1                        Doppler CLI Token                                            api (+1)
np.doppler.2                        Doppler Personal Token                                       api (+1)
np.doppler.3                        Doppler Service Token                                        api (+1)
np.doppler.4                        Doppler Service Account Token                                api (+1)
np.doppler.5                        Doppler SCIM Token                                           api (+1)
np.doppler.6                        Doppler Audit Token                                          api (+1)
kingfisher.dotnet.connstring.1      .NET Connection String with Password                         fuzzy (+2)
kingfisher.dotnet.connstring.2      .NET Connection String with Integrated Security              identifier
kingfisher.drone.1                  DroneCI Access Token                                         
np.dropbox.1                        Dropbox Access Token                                         api (+1)
kingfisher.duffel.1                 Duffel API Token                                             
np.dynatrace.1                      Dynatrace Token                                              api (+1)
kingfisher.easypost.1               EasyPost API token                                           
kingfisher.elevenlabs.1             ElevenLabs API Key                                           
kingfisher.endorlabs.1              Endor Labs API Key                                           
kingfisher.endorlabs.2              Endor Labs API Secret                                        
kingfisher.eraser.1                 Eraser API Key                                               
kingfisher.eventbrite.1             Eventbrite API Key                                           
kingfisher.exa.1                    Exa AI API Key                                               
np.facebook.1                       Facebook Secret Key                                          api (+2)
np.facebook.2                       Facebook Access Token                                        api (+1)
np.facebook.3                       Facebook App Credentials                                     api (+1)
kingfisher.fastly.1                 Fastly API token                                             
np.figma.1                          Figma Personal Access Token                                  api (+2)
kingfisher.fileio.1                 FileIO Secret Key                                            
kingfisher.filezilla.1              FileZilla base64 encoded password                            
kingfisher.filezilla.2              FileZilla stored password (Pass plaintext)                   
kingfisher.finicity.1               Finicity API token                                           
kingfisher.finicity.2               Finicity client secret                                       
kingfisher.finnhub.1                Finnhub API Token                                            
np.firebase.1                       Firebase Cloud Messaging Server Key                          api (+1)
np.firebase.2                       Firebase Cloud Messaging Device Token                        api (+1)
np.firecrawl.1                      Firecrawl API Key                                            api (+1)
kingfisher.firefox.1                Firefox Encrypted Password                                   secret
kingfisher.firefox.2                Firefox Encrypted Username                                   secret
kingfisher.fireworks.1              Fireworks.ai API Key                                         
kingfisher.fleetbase.1              Fleetbase API Key                                            api (+1)
kingfisher.flickr.1                 Flickr API Key                                               
kingfisher.flickr.2                 Flickr OAuth Token                                           
kingfisher.flyio.1                  Fly.io API Token                                             
kingfisher.foursquare.1             Foursquare Client ID                                         
kingfisher.foursquare.2             Foursquare Client Secret                                     
kingfisher.frame.io.1               Frame.io API token                                           
kingfisher.frameio.1                Frame.io API Token                                           
kingfisher.freshbooks.1             FreshBooks Access Token                                      
kingfisher.freshdesk.1              Freshdesk Domain                                             
kingfisher.freshdesk.2              Freshdesk API Key                                            
kingfisher.friendli.1               Friendli.ai API Key                                          
kingfisher.gcp.1                    GCP API Token                                                
kingfisher.gcp.3                    GCP Private Key ID                                           
np.generic.1                        Generic Secret                                               fuzzy (+2)
np.generic.2                        Generic API Key                                              fuzzy (+2)
np.generic.3                        Generic Username and Password                                fuzzy (+2)
np.generic.4                        Generic Username and Password                                fuzzy (+2)
np.generic.5                        Generic Password                                             fuzzy (+2)
np.generic.6                        Generic Password                                             fuzzy (+2)
np.generic.7                        Credentials in .NET System.Net.NetworkCredential             fuzzy (+2)
np.generic.8                        Credentials in .NET System.DirectoryServices.DirectoryEntry  fuzzy (+2)
np.generic.9                        Sensitive Value in .NET Configuration                        fuzzy (+2)
np.generic.10                       Connection String in .NET Configuration                      fuzzy (+2)
np.generic.11                       Generic Password                                             fuzzy (+2)
np.generic.12                       Generic Password                                             fuzzy (+2)
np.generic.13                       Generic Username and Password                                fuzzy (+2)
np.generic.14                       Generic Username and Password                                fuzzy (+2)
np.generic.15                       Generic Secret                                               fuzzy (+2)
np.generic.16                       Generic Secret                                               fuzzy (+2)
np.generic.19                       Hardcoded Credential in JSON Key-Value Pair                  fuzzy (+2)
np.gitalk.1                         Gitalk OAuth Credentials                                     api (+2)
np.github.1                         GitHub Personal Access Token                                 api (+1)
np.github.2                         GitHub OAuth Access Token                                    api (+1)
np.github.3                         GitHub App Token                                             api (+1)
np.github.4                         GitHub Refresh Token                                         api (+1)
np.github.5                         GitHub Client ID                                             api (+2)
np.github.6                         GitHub Secret Key                                            api (+2)
np.github.8                         GitHub App Installation Token (JWT format)                   api (+1)
np.github.7                         GitHub Personal Access Token (fine-grained permissions)      api (+1)
np.gitlab.1                         GitLab Runner Registration Token                             api (+1)
np.gitlab.2                         GitLab Personal Access Token                                 api (+1)
np.gitlab.3                         GitLab Pipeline Trigger Token                                api (+1)
np.gitlab.4                         GitLab Routable Personal Access Token                        api (+1)
kingfisher.gitter.1                 Gitter Access Token                                          
kingfisher.gocardless.1             GoCardless API Token                                         api (+2)
np.google.1                         Google Client ID                                             api (+1)
np.google.2                         Google OAuth Client Secret                                   api (+1)
np.google.3                         Google OAuth Client Secret                                   api (+2)
np.google.4                         Google OAuth Access Token                                    api (+1)
np.google.5                         Google API Key                                               api (+1)
np.gcs.1                            Google Cloud Storage Bucket                                  api (+1)
np.gcs.2                            Google Cloud Storage Bucket                                  api (+1)
np.google.6                         Google OAuth Credentials                                     api (+2)
np.google.7                         Google API Key (Base64 Encoded)                              api (+2)
np.google.8                         Google Maps API Key                                          api (+1)
kingfisher.google.oauth2.1          Google OAuth2 Access Token                                   
kingfisher.gpp.1                    Group Policy Preferences cpassword                           secret
np.gradle.1                         Hardcoded Gradle Credentials                                 fuzzy (+1)
np.grafana.1                        Grafana API Token                                            api (+1)
np.grafana.2                        Grafana Cloud API Token                                      api (+1)
np.grafana.3                        Grafana Service Account Token                                api (+1)
np.groq.1                           Groq API Key                                                 api (+1)
kingfisher.guardian.1               Guardian API Key                                             
kingfisher.gumroad.1                Gumroad Access Token                                         
kingfisher.harness.pat.1            Harness Personal Access Token (PAT)                          
np.pwhash.1                         Password Hash (md5crypt)                                     hashed (+1)
np.pwhash.2                         Password Hash (bcrypt)                                       hashed (+1)
np.pwhash.3                         Password Hash (sha256crypt)                                  hashed (+1)
np.pwhash.4                         Password Hash (sha512crypt)                                  hashed (+1)
np.pwhash.5                         Password Hash (Cisco IOS PBKDF2 with SHA256)                 hashed (+1)
np.krb5.asrep.23.1                  Password Hash (Kerberos 5, etype 23, AS-REP)                 hashed (+1)
np.hashicorp.1                      Hashicorp Vault Service Token (< v1.10)                      fuzzy (+2)
np.hashicorp.2                      Hashicorp Vault Batch Token (< v1.10)                        fuzzy (+2)
np.hashicorp.3                      Hashicorp Vault Recovery Token (< v1.10)                     fuzzy (+2)
np.hashicorp.4                      Hashicorp Vault Service Token (>= v1.10)                     api (+1)
np.hashicorp.5                      Hashicorp Vault Batch Token (>= v1.10)                       api (+1)
np.hashicorp.6                      Hashicorp Vault Recovery Token (>= v1.10)                    api (+1)
np.hashicorp.7                      Hashicorp Vault Unseal Key                                   api (+2)
np.helpscout.1                      Help Scout OAuth Client Secret                               api (+1)
kingfisher.hereapi.1                HERE API Key                                                 
np.heroku.1                         Heroku API Key                                               api (+2)
kingfisher.honeycomb.1              Honeycomb API Key                                            
np.html.1                           HTML Password Input Pre-populated Credential                 secret (+1)
np.http.1                           HTTP Basic Authentication                                    secret (+2)
np.http.2                           HTTP Bearer Token                                            secret (+2)
titus.http-json.1                   HTTP Basic Authentication in JSON Header Record              secret (+2)
kingfisher.hubspot.1                HubSpot Private App Token                                    
np.huggingface.1                    HuggingFace User Access Token                                api (+1)
kingfisher.ibm.1                    IBM Cloud User API Key                                       
kingfisher.imagekit.1               ImageKit Private API Key                                     
kingfisher.infracost.1              Infracost API Token                                          
kingfisher.infura.1                 Infura API Key                                               api (+2)
np.instagram.1                      Instagram Graph API Access Token                             api (+1)
kingfisher.instantly.1              Instantly API Key                                            
kingfisher.intercom.1               Intercom API Token                                           
kingfisher.intra42.1                Intra42 Client ID                                            
kingfisher.intra42.2                Intra42 Client Secret (s-s4t2ud/af)                          
kingfisher.ionic.1                  Ionic API token                                              
kingfisher.ipstack.1                IpStack API Key                                              
np.iterable.1                       Iterable API Key                                             api (+1)
np.jamf.1                           JAMF Pro Credential                                          api (+1)
kingfisher.jdbc.1                   JDBC connection string with authority-inline credentials     secret
kingfisher.jdbc.2                   JDBC connection string with query-parameter credentials      secret
kingfisher.jdbc.3                   JDBC connection string with semicolon-property credentials   secret
kingfisher.jdbc.4                   JDBC Oracle connection string with slash credentials         secret
np.jenkins.1                        Jenkins Token or Crumb                                       api (+2)
np.jenkins.2                        Jenkins Setup Admin Password                                 fuzzy (+1)
np.jina.1                           Jina Search Foundation API Key                               api (+1)
kingfisher.jira.1                   Jira Domain                                                  
kingfisher.jira.2                   Jira Token                                                   
kingfisher.jotform.1                Jotform API Key                                              
kingfisher.jumpcloud.1              Jumpcloud API Key                                            
np.jwt.1                            JSON Web Token (base64url-encoded)                           api (+1)
np.jwt.2                            JSON Web Token Secret                                        fuzzy (+1)
np.jwt.3                            JSON Web Token Secret                                        fuzzy (+1)
np.kagi.1                           Kagi API Key                                                 api (+2)
np.keenio.1                         Keen.io API Key                                              api (+1)
kingfisher.kickbox.1                Kickbox API Key                                              
kingfisher.klaviyo.1                Klaviyo API Key                                              
kingfisher.klingai.1                Kling AI Secret Key                                          
np.kubernetes.1                     Kubernetes Bootstrap Token                                   api (+2)
np.kubernetes.2                     Kubernetes Bootstrap Token                                   api (+1)
kingfisher.langchain.1              LangSmith Personal Access Token                              
kingfisher.langchain.2              LangSmith Service Key                                        
kingfisher.lark.1                   LarkSuite Tenant Access Token                                
kingfisher.lark.2                   LarkSuite User Access Token                                  
kingfisher.lark.3                   LarkSuite App Access Token                                   
kingfisher.launchdarkly.1           LaunchDarkly Access Token                                    
kingfisher.launchdarkly.2           LaunchDarkly Client-side ID                                  
kingfisher.line.1                   Line Messaging API Token                                     
kingfisher.linear.1                 Linear API Key                                               
np.linkedin.1                       LinkedIn Client ID                                           api (+2)
np.linkedin.2                       LinkedIn Secret Key                                          api (+2)
np.linkedin.3                       LinkedIn Access Token                                        api (+2)
kingfisher.lob.1                    Lob API Key                                                  
kingfisher.lob.2                    Lob Publishable API Key                                      
np.lokalise.1                       Lokalise API Token                                           api (+1)
kingfisher.looker.1                 Looker Base URL                                              
kingfisher.looker.2                 Looker Client ID                                             
kingfisher.looker.3                 Looker Client Secret                                         
np.mailchimp.1                      MailChimp API Key                                            api (+2)
np.mailgun.1                        Mailgun API Key                                              api (+2)
kingfisher.mailjet.1                MailJetSMS API Key                                           
kingfisher.mailjet.2                MailJet Basic Auth                                           
kingfisher.mandrill.1               Mandrill API Key                                             api (+1)
np.mapbox.1                         Mapbox Public Access Token                                   api (+1)
np.mapbox.2                         Mapbox Secret Access Token                                   api (+2)
np.mapbox.3                         Mapbox Temporary Access Token                                api (+2)
kingfisher.mattermost.1             Mattermost URL                                               
kingfisher.mattermost.2             Mattermost Access Token                                      api (+1)
kingfisher.mattermost.3             Mattermost Incoming Webhook URL                              api (+1)
np.mattermost.1                     Mattermost Personal Access Token                             api (+2)
np.maven.1                          Maven Settings XML Credentials                               secret (+2)
kingfisher.maxmind.1                MaxMind License Key                                          
kingfisher.maxmind.2                MaxMind Account ID                                           
kingfisher.mergify.1                Mergify Application API Key                                  
kingfisher.messagebird.1            MessageBird API Token                                        
np.msteams.1                        Microsoft Teams Webhook                                      api (+1)
kingfisher.microsoftteamswebhook.1  Microsoft Teams Webhook                                      
kingfisher.mistral.1                Mistral AI API Key                                           
kingfisher.monday.1                 Monday.com API Key                                           
np.mongodb.1                        Credentials in MongoDB Connection String                     secret
kingfisher.mongodb.1                MongoDB API Private Key                                      
kingfisher.mongodb.2                MongoDB API PUBLIC Key                                       
kingfisher.mongodb.3                MongoDB URI Connection String                                
kingfisher.mongodb.4                MongoDB Atlas Service Account Token                          
kingfisher.mysql.1                  MySQL URI with Credentials                                   
np.nasa.1                           NASA API Key                                                 api (+2)
kingfisher.netlify.1                Netlify API Key                                              
kingfisher.netlify.2                Netlify API Key                                              
np.netrc.1                          netrc Credentials                                            secret
np.newrelic.1                       New Relic License Key                                        secret
np.newrelic.2                       New Relic License Key                                        secret
np.newrelic.3                       New Relic API Service Key                                    api (+1)
np.newrelic.4                       New Relic Admin API Key                                      api (+1)
np.newrelic.5                       New Relic Insights Insert Key                                api (+1)
np.newrelic.6                       New Relic Insights Query Key                                 api (+1)
np.newrelic.7                       New Relic REST API Key                                       api (+1)
np.newrelic.8                       New Relic Pixie API Key                                      api (+1)
np.newrelic.9                       New Relic Pixie Deploy Key                                   api (+1)
kingfisher.ngrok.1                  Ngrok API Key                                                
kingfisher.notion.1                 Notion Legacy Token                                          
kingfisher.notion.2                 Notion Token                                                 
kingfisher.notion.3                 Notion OAuth Refresh Token                                   
np.npm.1                            NPM Access Token (fine-grained)                              api (+1)
np.nuget.1                          NuGet API Key                                                api (+1)
kingfisher.nvidia.nim.1             NVIDIA NIM API Key                                           
kingfisher.nylas.api_uri.1          Nylas API URI                                                
kingfisher.nylas.1                  Nylas API Key                                                
kingfisher.nytimes.1                New York Times API Key                                       
np.odbc.1                           Credentials in ODBC Connection String                        fuzzy (+1)
np.okta.1                           Okta API Token                                               api (+1)
kingfisher.ollama.1                 Ollama API Key                                               
kingfisher.1password.1              1Password Service-Account Token                              
kingfisher.1password.2              1Password Account Secret Key                                 
np.openai.1                         OpenAI API Key                                               api (+1)
kingfisher.openrouter.1             OpenRouter API Key                                           
kingfisher.openweather.1            OpenWeather Map API Key                                      
kingfisher.opsgenie.1               OpsGenie API Key                                             
kingfisher.optimizely.1             Optimizely Personal Access Token                             
kingfisher.orcarouter.1             OrcaRouter Cyber Inference API Key                           api (+1)
kingfisher.owlbot.1                 Owlbot API Key                                               
kingfisher.packagecloud.1           PackageCloud API Key                                         
kingfisher.pagerduty.1              PagerDuty API Key                                            
np.particleio.1                     particle.io Access Token                                     api (+1)
np.particleio.2                     particle.io Access Token                                     api (+1)
kingfisher.pastebin.1               Pastebin API Key                                             
kingfisher.paypal.1                 PayPal OAuth Client ID                                       
kingfisher.paypal.2                 PayPal OAuth Secret                                          
kingfisher.paystack.1               Paystack API Key                                             
kingfisher.pdflayer.1               PdfLayer API Key                                             
np.pem.1                            PEM-Encoded Private Key                                      secret
np.pem.2                            Base64-PEM-Encoded Private Key                               secret
np.pendo.1                          Pendo Integration Key                                        api (+1)
kingfisher.perplexity.1             Perplexity AI API Key                                        
np.phpmailer.1                      PHPMailer Credentials                                        fuzzy (+1)
kingfisher.plaid.1                  Plaid Client ID (helper)                                     
kingfisher.plaid.2                  Plaid Secret (Production)                                    
kingfisher.plaid.3                  Plaid Secret (Sandbox)                                       
kingfisher.plaid.4                  Plaid Access Token (Production)                              
kingfisher.plaid.5                  Plaid Access Token (Sandbox)                                 
kingfisher.planetscale.1            PlanetScale API Token                                        
kingfisher.planetscale.2            PlanetScale Username                                         
np.postgres.1                       Credentials in PostgreSQL Connection URI                     secret
kingfisher.posthog.1                PostHog Project API Key                                      
kingfisher.posthog.2                PostHog Personal API Key                                     
np.postman.1                        Postman API Key                                              api (+1)
np.postmark.1                       Postmark API Token                                           fuzzy (+2)
kingfisher.powershell.1             PowerShell SecureString Conversion                           fuzzy (+2)
kingfisher.powershell.2             PowerShell PSCredential Constructor                          fuzzy (+2)
kingfisher.prefect.1                Prefect API Token                                            
kingfisher.privkey.1                Contains encrypted RSA private key                           
kingfisher.privkey.2                Contains Private Key                                         
np.psexec.1                         Credentials in PsExec Invocation                             fuzzy (+1)
kingfisher.pubnub.1                 PubNub Publish Key                                           
kingfisher.pubnub.2                 PubNub Subscription Key                                      
kingfisher.pulumi.1                 Pulumi API Key                                               
np.pypi.1                           PyPI Upload Token                                            api (+1)
kingfisher.rabbitmq.1               RabbitMQ Credential                                          
kingfisher.rapidapi.1               RapidAPI Key                                                 
np.razorpay.1                       Razorpay API Key                                             api (+1)
np.razorpay.2                       Razorpay Test API Key                                        api (+2)
kingfisher.rdp.1                    RDP File Saved Password                                      secret
np.reactapp.1                       React App Username                                           fuzzy (+1)
np.reactapp.2                       React App Password                                           fuzzy (+1)
kingfisher.readme.1                 ReadMe API Key                                               
kingfisher.recaptcha.1              reCAPTCHA API Key                                            
np.redis.1                          Redis URI Connection String                                  secret (+1)
np.redis.2                          Python Redis Client Debug Output                             secret
kingfisher.replicate.1              Replicate API Token                                          
kingfisher.resend.api_key.1         Resend API Key                                               api (+1)
kingfisher.retellai.api_key.1       Retell AI API Key                                            api (+1)
np.retool.1                         Retool Workflow API Key                                      api (+1)
kingfisher.riot.1                   Riot Platform Host                                           
kingfisher.riot.2                   Riot Games API Key                                           
np.rubygems.1                       RubyGems API Key                                             api (+1)
kingfisher.runway.1                 Runway API Key                                               
kingfisher.s3uri.1                  S3 Bucket URI                                                identifier
np.salesforce.1                     Salesforce Access Token                                      api (+1)
np.sauce.1                          Sauce Token                                                  api (+2)
kingfisher.scale.1                  Scale API Key                                                
kingfisher.scale.2                  Scale Callback Auth Key                                      
kingfisher.scalingo.1               Scalingo API Token                                           
kingfisher.scraperapi.1             ScraperAPI Key                                               
np.segment.1                        Segment Public API Token                                     api (+1)
kingfisher.sendbird.1               Sendbird Application ID                                      
kingfisher.sendbird.2               Sendbird API Token                                           
np.sendgrid.1                       SendGrid API Key                                             api (+1)
kingfisher.sendinblue.1             Sendinblue API Token                                         api
kingfisher.sentry.1                 Sentry Access Token                                          
kingfisher.sentry.2                 Sentry Organization Token                                    
kingfisher.sentry.3                 Sentry User Token                                            
kingfisher.sentry.4                 Sentry DSN                                                   
kingfisher.shippo.1                 Shippo API Token                                             
kingfisher.shodan.1                 SHODAN API Key                                               
np.shopify.1                        Shopify Domain                                               identifier
np.shopify.2                        Shopify App Secret                                           api (+1)
np.shopify.3                        Shopify Access Token (Public App)                            api (+1)
np.shopify.4                        Shopify Access Token (Custom App)                            api (+1)
np.shopify.5                        Shopify Access Token (Legacy Private App)                    api (+1)
np.slack.2                          Slack Bot Token                                              api (+1)
np.slack.4                          Slack User Token                                             api (+1)
np.slack.5                          Slack App Token                                              api (+1)
np.slack.6                          Slack Legacy Bot Token                                       api (+1)
np.slack.7                          Slack Workflow Webhook                                       api (+1)
np.slack.8                          Slack Trigger URL                                            api (+1)
np.slack.3                          Slack Webhook                                                api (+1)
kingfisher.snyk.1                   Snyk API Key                                                 
kingfisher.sonarcloud.1             SonarCloud API Token                                         
np.sonarqube.1                      SonarQube Token                                              api (+2)
np.sourcegraph.1                    Sourcegraph Access Token                                     api (+1)
np.spotify.1                        Spotify Access Token                                         api (+1)
kingfisher.sqlddl.1                 SQL Account Creation with Password                           secret
np.square.1                         Square Access Token                                          api (+1)
np.square.2                         Square OAuth Secret                                          api (+1)
kingfisher.sslmate.1                SslMate API Key                                              
kingfisher.stabilityai.1            Stability AI API Key                                         
np.stackhawk.1                      StackHawk API Key                                            api (+1)
kingfisher.statuspage.1             Statuspage API Key                                           
np.stripe.3                         Stripe Publishable API Key                                   api (+1)
np.stripe.1                         Stripe API Key                                               api (+1)
np.stripe.2                         Stripe API Test Key                                          api (+2)
kingfisher.supabase.1               Supabase Management Token                                    
kingfisher.supabase.2               Supabase Project API Key                                     
kingfisher.supabase.3               Supabase Project URL                                         
kingfisher.tailscale.1              Tailscale API Key                                            
np.tavily.1                         Tavily API Key                                               api (+1)
np.teamcity.1                       TeamCity API Token                                           
np.telegram.1                       Telegram Bot Token                                           api (+1)
np.thingsboard.1                    ThingsBoard Access Token                                     api (+2)
np.thingsboard.2                    ThingsBoard Provision Device Key                             api (+1)
np.thingsboard.3                    ThingsBoard Provision Device Secret                          api (+2)
kingfisher.together.1               Together.ai API Key                                          
kingfisher.travisci.1               Travis CI Token                                              
kingfisher.travisci.2               Travis CI Encrypted Variable                                 
np.truenas.1                        TrueNAS API Key (WebSocket)                                  api (+2)
np.truenas.2                        TrueNAS API Key (REST API)                                   api (+2)
np.truenas.3                        TrueNAS API Key (keyword proximity)                          api (+2)
np.twilio.1                         Twilio API Key                                               api (+2)
np.twitch.1                         Twitch Stream Key                                            api (+1)
np.twitter.1                        Twitter/X Client ID                                          api (+2)
np.twitter.2                        Twitter/X Secret Key                                         api (+2)
np.twitter.3                        Twitter/X Bearer Token                                       api (+1)
np.twitter.4                        Twitter/X Access Token                                       api (+1)
kingfisher.typeform.1               Typeform API Token                                           
kingfisher.unattend.1               Windows Unattend.xml Administrator Password                  secret
kingfisher.unattend.2               Windows Unattend.xml AutoLogon Password                      secret
kingfisher.uri.1                    URI with Username and Secret                                 
kingfisher.vastai.1                 Vast.ai API Key                                              
kingfisher.vercel.1                 Vercel API Token                                             
kingfisher.viewstate.1              ASP.NET MachineKey Validation Key                            secret
kingfisher.viewstate.2              ASP.NET MachineKey Decryption Key                            secret
np.vmware.1                         Credentials in Connect-VIServer Invocation                   fuzzy (+1)
kingfisher.voyageai.api_key         Voyage AI API Key                                            
np.wakatime.1                       WakaTime API Key                                             api (+1)
np.wakatime.2                       WakaTime Prefixed API Key                                    api (+1)
kingfisher.wandb.1                  Weights and Biases API Key                                   
titus.wandb.1                       Weights and Biases API Key (v1)                              
np.wireguard.1                      WireGuard Private Key                                        fuzzy (+1)
np.wireguard.2                      WireGuard Preshared Key                                      fuzzy (+1)
np.wpengine.1                       WPEngine API Key                                             api (+1)
kingfisher.xai.1                    xAI (Grok) API Key                                           
kingfisher.yandex.1                 Yandex API Key                                               
kingfisher.yelp.1                   Yelp API Key                                                 
np.youtube.1                        YouTube API Key                                              api (+1)
np.zapier.1                         Zapier Webhook URL                                           api (+2)
np.zendesk.1                        Zendesk API Token                                            api (+1)
kingfisher.zhipu.1                  Zhipu (BigModel) API Key                                     
kingfisher.zohocrm.1                Zoho CRM API Access Token                                    
kingfisher.zuplo.1                  Zuplo API Key                                         
```
{% endcode %}

* **`--rules-include`:** include a specific rules or a string of rules.&#x20;
* **`--rules-exclude`**: exclude a specific rules or a string of rules.&#x20;

## Rulesets&#x20;

### Default&#x20;

{% hint style="info" %}
_Note that even if we don't explicitly specify a ruleset, the default ruleset will still be used._
{% endhint %}

```bash
titus scan /home/kali/titus-lab --ruleset default --output ./default_ruleset.ds
```

<figure><img src="../../.gitbook/assets/image (2032).png" alt=""><figcaption></figcaption></figure>

<details>

<summary><strong>Default Execution</strong></summary>

**Proof that `default ruleset` is executed when we didn't specify any ruleset**

{% code expandable="true" %}
```
titus scan /home/kali/titus-lab --output ./default.ds
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2033).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>Rules Used in default</strong></summary>

{% code expandable="true" %}
```bash
rulesets:

- id: default

  name: Nosey Parker default rules

  description: |
    This ruleset includes rules that detect secrets, such as API tokens and user-selected passwords.
    Rules that detect other things, such as public identifiers, public keys, and asset identifiers, are not included in this set.

    The rules included in this set typically have high precision, or in other words, few false positives.


  include_rule_ids:
  - np.adafruit.1     # Adafruit IO Key
  - np.adobe.1        # Adobe OAuth Client Secret
  - np.age.2          # Age Identity (X22519 secret key)
  - np.atlassian.1    # Atlassian Cloud API Token
  - np.anthropic.1    # Anthropic API Key
  - np.artifactory.1  # Artifactory API Key
  - np.amplitude.1    # Amplitude API Key
  - np.ansible.1      # Ansible Vault Encrypted Secret
  - np.appcenter.1    # Visual Studio App Center API Token
  - np.appsync.1      # AWS AppSync API Key
  - np.auth0.1        # Auth0 Application Credentials
  - np.aws.2          # AWS Secret Access Key
  - np.aws.4          # AWS Session Token
  - np.aws.5          # Amazon MWS Auth Token
  - np.aws.6          # Amazon API Credentials
  - np.azure.1        # Azure Connection String
  - np.azure.2        # Azure App Configuration Connection String
  - np.azure.3        # Azure Personal Access Token
  - np.azure.4        # Azure DevOps Personal Access Token
  - np.azure.5        # Azure API Management Subscription Key
  - np.azure.6        # Azure Notification Hub Access Key
  - np.azure.7        # Azure AD Client Secret
  - np.azure.8        # Azure Service Principal Credentials
  - np.bitbucket.1    # Bitbucket App Password
  - np.blynk.1        # Blynk Device Access Token
  - np.blynk.2        # Blynk Organization Access Token
  - np.blynk.3        # Blynk Organization Access Token
  - np.blynk.8        # Blynk Organization Client Credentials
  - np.blynk.9        # Blynk Organization Client Credentials
  - np.branchio.1     # Branch.io Live Key
  - np.branchio.2     # Branch.io Test Key
  - np.browserstack.1 # BrowserStack Access Key
  - np.calendly.1     # Calendly Personal Access Token
  - np.codeclimate.1  # CodeClimate
  - np.cratesio.1     # crates.io API Key
  - np.cypress.1      # Cypress Record Key
  - np.databricks.1   # Databricks Personal Access Token
  - np.delighted.1    # Delighted API Key
  - np.deviantart.1   # DeviantArt Access Token
  - np.django.1       # Django Secret Key
  - np.dtrack.1       # Dependency-Track API Key
  - np.digitalocean.1 # DigitalOcean Application Access Token
  - np.digitalocean.2 # DigitalOcean Personal Access Token
  - np.digitalocean.3 # DigitalOcean Refresh Token
  - np.dockerhub.1    # Docker Hub Personal Access Token
  - np.doppler.1      # Doppler CLI Token
  - np.doppler.2      # Doppler Personal Token
  - np.doppler.3      # Doppler Service Token
  - np.doppler.4      # Doppler Service Account Token
  - np.doppler.5      # Doppler SCIM Token
  - np.doppler.6      # Doppler Audit Token
  - np.dropbox.1      # Dropbox Access Token
  - np.dynatrace.1    # Dynatrace Token
  - np.facebook.1     # Facebook Secret Key
  - np.facebook.2     # Facebook Access Token
  - np.facebook.3     # Facebook App Credentials
  - np.figma.1        # Figma Personal Access Token
  - np.firebase.1     # Firebase Cloud Messaging Server Key
  - np.firecrawl.1    # Firecrawl API Key
  - np.generic.1      # Generic Secret
  - np.generic.2      # Generic API Key
  - np.generic.3      # Generic Username and Password
  - np.generic.4      # Generic Username and Password
  - np.generic.5      # Generic Password
  - np.generic.6      # Generic Password
  - np.generic.7      # Credentials in .NET System.Net.NetworkCredential
  - np.generic.8      # Credentials in .NET System.DirectoryServices.DirectoryEntry
  - np.generic.9      # Sensitive value in .NET configuration
  - np.generic.10     # Connection string in .NET configuration
  - np.generic.11     # Generic Password
  - np.generic.12     # Generic Password
  - np.generic.13     # Generic Credentials
  - np.generic.14     # Generic Credentials
  - np.generic.15     # Generic Secret
  - np.generic.16     # Generic Secret
  - np.generic.17     # Generic Password in JavaScript Object (noisy; opt-in via --include-noisy)
  - np.generic.18     # Generic Username and Password in JavaScript Object (noisy; opt-in via --include-noisy)
  - np.generic.19     # Hardcoded Credential in JSON Key-Value Pair
  - np.gitalk.1       # Gitalk OAuth Credentials
  - np.github.1       # GitHub Personal Access Token
  - np.github.2       # GitHub OAuth Access Token
  - np.github.3       # GitHub App Token
  - np.github.4       # GitHub Refresh Token
  - np.github.6       # GitHub Secret Key
  - np.github.7       # GitHub Personal Access Token
  - np.github.8       # GitHub App Installation Token (JWT format)
  - np.gitlab.1       # GitLab Runner Registration Token
  - np.gitlab.2       # GitLab Personal Access Token
  - np.gitlab.3       # GitLab Pipeline Trigger Token
  - np.gitlab.4       # GitLab Routable Personal Access Token
  - np.google.2       # Google OAuth Client Secret (prefixed)
  - np.google.3       # Google OAuth Client Secret
  - np.google.4       # Google OAuth Access Token
  - np.google.5       # Google API Key
  - np.google.6       # Google OAuth Credentials
  - np.google.7       # Google API Key (Base64 Encoded)
  - np.google.8       # Google Maps API Key
  - np.gradle.1       # Hardcoded Gradle Credentials
  - np.grafana.1      # Grafana API Token
  - np.grafana.2      # Grafana Cloud API Token
  - np.grafana.3      # Grafana Service Account Token
  - np.groq.1         # Groq API Key
  - np.helpscout.1    # Help Scout OAuth Client Secret
  - np.hashicorp.1    # Hashicorp Vault Service Token (< v1.10)
  - np.hashicorp.2    # Hashicorp Vault Batch Token (< v1.10)
  - np.hashicorp.3    # Hashicorp Vault Recovery Token (< v1.10)
  - np.hashicorp.4    # Hashicorp Vault Service Token (>= v1.10)
  - np.hashicorp.5    # Hashicorp Vault Batch Token (>= v1.10)
  - np.hashicorp.6    # Hashicorp Vault Recovery Token (>= v1.10)
  - np.hashicorp.7    # Hashicorp Vault Unseal Key
  - np.heroku.1       # Heroku API Key
  - np.html.1         # HTML Password Input Pre-populated Credential
  - np.http.1         # HTTP Basic Authentication
  - np.http.2         # HTTP Bearer Token
  - titus.http-json.1 # HTTP Basic Authentication in JSON Header Record
  - np.huggingface.1  # HuggingFace User Access Token
  - np.instagram.1    # Instagram Graph API Access Token
  - np.iterable.1     # Iterable API Key
  - np.jenkins.1      # Jenkins Token or Crumb
  - np.jenkins.2      # Jenkins Setup Admin Password
  - np.jina.1         # Jina Search Foundation API Key
  - np.jwt.1          # JSON Web Token (base64url-encoded)
  - np.jwt.2          # JSON Web Token Secret
  - np.jwt.3          # JSON Web Token Secret
  - np.kagi.1         # Kagi API Key
  - np.keenio.1       # Keen.io API Key
  - np.kubernetes.1   # Kubernetes Bootstrap Token
  - np.kubernetes.2   # Kubernetes Bootstrap Token
  - np.lokalise.1     # Lokalise API Token
  - np.linkedin.2     # LinkedIn Secret Key
  - np.linkedin.3     # LinkedIn Access Token
  - np.mailchimp.1    # MailChimp API Key
  - np.mailgun.1      # Mailgun API Key
  - np.mattermost.1   # Mattermost Personal Access Token
  - np.mapbox.2       # Mapbox Secret Access Token
  - np.mapbox.3       # Mapbox Temporary Access Token
  - np.maven.1        # Maven Settings XML Credentials
  - np.msteams.1      # Microsoft Teams Webhook
  - np.mongodb.1      # Credentials in MongoDB Connection String
  - np.nasa.1         # NASA API Key
  - np.netrc.1        # netrc Credentials
  - np.newrelic.1     # New Relic License Key
  - np.newrelic.2     # New Relic License Key (non-suffixed)
  - np.newrelic.3     # New Relic API Service Key
  - np.newrelic.4     # New Relic Admin API Key
  - np.newrelic.5     # New Relic Insights Insert Key
  - np.newrelic.6     # New Relic Insights Query Key
  - np.newrelic.7     # New Relic REST API Key
  - np.newrelic.8     # New Relic Pixie API Key
  - np.newrelic.9     # New Relic Pixie Deploy Key
  - np.npm.1          # NPM Access Token (fine-grained)
  - np.nuget.1        # NuGet API Key
  - np.odbc.1         # Credentials in ODBC Connection String
  - np.okta.1         # Okta API Token
  - np.openai.1       # OpenAI API Key
  - np.pendo.1        # Pendo Integration Key
  - np.particleio.1   # particle.io Access Token
  - np.particleio.2   # particle.io Access Token
  - np.pem.1          # PEM-Encoded Private Key
  - np.pem.2          # Base64-PEM-Encoded Private Key
  - np.phpmailer.1    # PHPMailer Credentials
  - np.postgres.1     # Credentials in PostgreSQL Connection URI
  - np.postman.1      # Postman API Key
  - np.postmark.1     # Postmark API Token
  - np.psexec.1       # Credentials in PsExec Command
  - np.pypi.1         # PyPI Upload Token
  - np.razorpay.1     # Razorpay API Key
  - np.razorpay.2     # Razorpay Test API Key
  - np.reactapp.1     # React App Username
  - np.reactapp.2     # React App Password
  - np.redis.1        # Redis URI Connection String
  - np.redis.2        # Python Redis Client Debug Output
  - np.retool.1       # Retool Workflow API Key
  - np.rubygems.1     # RubyGems API Key
  - np.salesforce.1   # Salesforce Access Token
  - np.sauce.1        # Sauce Token
  - np.sendgrid.1     # SendGrid API Key
  - np.shopify.2      # Shopify App Secret
  - np.shopify.3      # Shopify Access Token (Public App)
  - np.shopify.4      # Shopify Access Token (Custom App)
  - np.shopify.5      # Shopify Access Token (Legacy Private App)
  - np.spotify.1      # Spotify Access Token
  - np.slack.2        # Slack Bot Token
  - np.slack.3        # Slack Webhook
  - np.slack.4        # Slack User Token
  - np.slack.5        # Slack App Token
  - np.slack.6        # Slack Legacy Bot Token
  - np.sonarqube.1    # SonarQube Token
  - np.sourcegraph.1  # Sourcegraph Access Token
  - np.square.1       # Square Access Token
  - np.square.2       # Square OAuth Secret
  - np.stackhawk.1    # StackHawk API Key
  - np.stripe.1       # Stripe API Key
  - np.stripe.2       # Stripe API Test Key
  - np.stripe.3       # Stripe Publishable API Key
  - np.tavily.1       # Tavily API Key
  - np.teamcity.1     # TeamCity API Token
  - np.telegram.1     # Telegram Bot Token
  - np.thingsboard.1  # ThingsBoard Access Token
  - np.thingsboard.2  # ThingsBoard Provision Device Key
  - np.thingsboard.3  # ThingsBoard Provision Device Secret
  - np.truenas.1      # TrueNAS API Key (WebSocket)
  - np.truenas.2      # TrueNAS API Key (REST API)
  - np.truenas.3      # TrueNAS API Key (keyword proximity)
  - np.twilio.1       # Twilio API Key
  - np.twitter.2      # Twitter Secret Key
  - np.twitter.3      # Twitter/X Bearer Token
  - np.twitter.4      # Twitter/X Access Token
  - np.twitch.1       # Twitch Stream Key
  - np.vmware.1       # Credentials in Connect-VIServer Command
  - np.wakatime.1     # WakaTime API Key
  - np.wakatime.2     # WakaTime Prefixed API Key
  - np.wireguard.1    # WireGuard Private Key
  - np.wireguard.2    # WireGuard Preshared Key
  - np.wpengine.1     # WPEngine API Key
  - np.youtube.1      # YouTube API Key
  - np.zapier.1       # Zapier Webhook URL
  - np.zendesk.1      # Zendesk API Token
  # Kingfisher rules
  - kingfisher.1password.1              # 1Password Service-Account Token
  - kingfisher.ai21studio.1             # AI21 Studio API Key
  - kingfisher.airbrake.1               # Airbrake User Key
  - kingfisher.airtable.1               # Airtable Personal Access Token
  - kingfisher.airtable.2               # Airtable OAuth Token
  - kingfisher.aiven.1                  # Aiven API Key
  - kingfisher.alchemy.1                # Alchemy API Key
  - kingfisher.algolia.1                # Algolia Admin API Key
  - kingfisher.algolia.2                # Algolia Application ID
  - kingfisher.alibabacloud.1           # Alibaba Access Key ID
  - kingfisher.alibabacloud.2           # Alibaba Access Key Secret
  - kingfisher.anypoint.1               # Anypoint API Key
  - kingfisher.apify.1                  # Apify API Token
  - kingfisher.apollo.1                 # Apollo API Key
  - kingfisher.asana.1                  # Asana Client ID
  - kingfisher.asana.2                  # Asana Client Secret
  - kingfisher.asana.3                  # Asana OAuth / Personal Access Token
  - kingfisher.assemblyai.1             # AssemblyAI API Key
  - kingfisher.authress.1               # Authress Service Client Access Key
  - kingfisher.azure.devops.1           # Azure DevOps Organization
  - kingfisher.azure.devops.2           # Azure DevOps Personal Access Token
  - kingfisher.azureopenai.1            # Azure OpenAI API Key
  - kingfisher.azureopenai.2            # Azure OpenAI API Key (Extended Format)
  - kingfisher.azureopenai.host.1       # Azure OpenAI Host
  - kingfisher.azuresearch.key.1        # Azure Search Query Key
  - kingfisher.azuresearch.url.1        # Azure Search URL
  - kingfisher.azurestorage.1a          # Azure Storage Account Name (Connection String)
  - kingfisher.azurestorage.1b          # Azure Storage Account Name (Blob Endpoint)
  - kingfisher.azurestorage.1c          # Azure Storage Account Name (Label)
  - kingfisher.azurestorage.2           # Azure Storage Account Key
  - kingfisher.baremetrics.1            # Baremetrics API Key
  - kingfisher.baseten.1                # Baseten API Key
  - kingfisher.beamer.1                 # Beamer API token
  - kingfisher.bitly.1                  # Bitly Access Token
  - kingfisher.buildkite.1              # Buildkite API Key
  - kingfisher.cerebras.1               # Cerebras AI API Key
  - kingfisher.circleci.1               # CircleCI API Personal Access Token
  - kingfisher.circleci.2               # CircleCI API Project Token
  - kingfisher.ciscomeraki.1            # Cisco Meraki API Key
  - kingfisher.clarifai.1               # Clarifai API Key
  - kingfisher.clay.1                   # Clay API Key
  - kingfisher.clearbit.1               # Clearbit API Key
  - kingfisher.clickhouse.1             # ClickHouse Cloud Secret Key
  - kingfisher.clickhouse.2             # ClickHouse Cloud Key ID
  - kingfisher.clojars.1                # Clojars Username
  - kingfisher.clojars.2                # Clojars API Token
  - kingfisher.cloudflare.1             # Cloudflare API Token
  - kingfisher.cloudflare.2             # Cloudflare CA Key
  - kingfisher.cloudinary.1             # Cloudinary URL Credential
  - kingfisher.cloudsight.1             # CloudSight API Key
  - kingfisher.codacy.1                 # Codacy API Key
  - kingfisher.codecov.1                # Codecov Access Token
  - kingfisher.coderabbit.1             # CodeRabbit API Key
  - kingfisher.cohere.1                 # Cohere API Key
  - kingfisher.coinbase.1               # Coinbase Access Token
  - kingfisher.coinbase.2               # Coinbase CDP API Key (ECDSA)
  - kingfisher.coinbase.3               # Coinbase CDP API Key (Ed25519)
  - kingfisher.confluent.1              # Confluent Client ID
  - kingfisher.confluent.2              # Confluent API Secret
  - kingfisher.confluent.3              # Confluent API Secret - Updated Format
  - kingfisher.contentful.1             # Contentful Delivery API Token
  - kingfisher.contentful.2             # Contentful Personal Access Token
  - kingfisher.coveralls.1              # Coveralls Repo Identifier
  - kingfisher.coveralls.2              # Coveralls Personal API Token
  - kingfisher.coze.1                   # Coze Personal Access Token
  - kingfisher.credentials.1            # Credentials in a URL
  - kingfisher.curl.1                   # Curl Basic Authentication Credentials
  - kingfisher.curl.2                   # Curl Header Authentication
  - kingfisher.cursor.1                 # Cursor Integrations (User) API Key
  - kingfisher.customerio.1             # Customer.io Tracking API Key
  - kingfisher.customerio.2             # Customer.io App API Key
  - kingfisher.datadog.1                # Datadog Site Domain
  - kingfisher.datadog.2                # Datadog API Key
  - kingfisher.datadog.3                # Datadog Application Key
  - kingfisher.datadog.4                # Datadog RUM Client Token
  - kingfisher.datagov.1                # Data.gov API Key
  - kingfisher.deepgram.1               # Deepgram API Key
  - kingfisher.definednetworking.1      # Defined Networking API Token
  - kingfisher.deviantart.1             # DeviantArt OAuth Client Secret
  - kingfisher.diffbot.1                # Diffbot API Key
  - kingfisher.discord.1                # Discord Webhook URL
  - kingfisher.discord.2                # Discord Bot Token
  - kingfisher.discord.3                # Discord Bot ID
  - kingfisher.disqus.1                 # Disqus API Key
  - kingfisher.docker.1                 # Docker Registry Credentials (auths JSON)
  - kingfisher.duffel.1                 # Duffel API Token
  - kingfisher.easypost.1               # EasyPost API token
  - kingfisher.elevenlabs.1             # ElevenLabs API Key
  - kingfisher.endorlabs.1              # Endor Labs API Key
  - kingfisher.endorlabs.2              # Endor Labs API Secret
  - kingfisher.eraser.1                 # Eraser API Key
  - kingfisher.eventbrite.1             # Eventbrite API Key
  - kingfisher.exa.1                    # Exa AI API Key
  - kingfisher.fastly.1                 # Fastly API token
  - kingfisher.fileio.1                 # FileIO Secret Key
  - kingfisher.filezilla.1              # FileZilla base64 encoded password
  - kingfisher.filezilla.2              # FileZilla stored password (Pass plaintext)
  - kingfisher.finicity.1               # Finicity API token
  - kingfisher.finicity.2               # Finicity client secret
  - kingfisher.finnhub.1                # Finnhub API Token
  - kingfisher.fireworks.1              # Fireworks.ai API Key
  - kingfisher.fleetbase.1              # Fleetbase API Key
  - kingfisher.flickr.1                 # Flickr API Key
  - kingfisher.flickr.2                 # Flickr OAuth Token
  - kingfisher.flyio.1                  # Fly.io API Token
  - kingfisher.foursquare.1             # Foursquare Client ID
  - kingfisher.foursquare.2             # Foursquare Client Secret
  - kingfisher.frame.io.1               # Frame.io API token
  - kingfisher.frameio.1                # Frame.io API Token
  - kingfisher.freshbooks.1             # FreshBooks Access Token
  - kingfisher.freshdesk.1              # Freshdesk Domain
  - kingfisher.freshdesk.2              # Freshdesk API Key
  - kingfisher.friendli.1               # Friendli.ai API Key
  - kingfisher.gcp.1                    # GCP API Token
  - kingfisher.gcp.3                    # GCP Private Key ID
  - kingfisher.gitter.1                 # Gitter Access Token
  - kingfisher.gocardless.1             # GoCardless API Token
  - kingfisher.google.oauth2.1          # Google OAuth2 Access Token
  - kingfisher.guardian.1               # Guardian API Key
  - kingfisher.gumroad.1                # Gumroad Access Token
  - kingfisher.harness.pat.1            # Harness Personal Access Token (PAT)
  - kingfisher.hereapi.1                # HERE API Key
  - kingfisher.honeycomb.1              # Honeycomb API Key
  - kingfisher.hubspot.1                # HubSpot Private App Token
  - kingfisher.ibm.1                    # IBM Cloud User API Key
  - kingfisher.imagekit.1               # ImageKit Private API Key
  - kingfisher.infracost.1              # Infracost API Token
  - kingfisher.infura.1                 # Infura API Key
  - kingfisher.instantly.1              # Instantly API Key
  - kingfisher.intercom.1               # Intercom API Token
  - kingfisher.intra42.1                # Intra42 Client ID
  - kingfisher.intra42.2                # Intra42 Client Secret (s-s4t2ud/af)
  - kingfisher.ionic.1                  # Ionic API token
  - kingfisher.ipstack.1                # IpStack API Key
  - kingfisher.jdbc.1                   # JDBC connection string with authority-inline credentials
  - kingfisher.jdbc.2                   # JDBC connection string with query-parameter credentials
  - kingfisher.jdbc.3                   # JDBC connection string with semicolon-property credentials
  - kingfisher.jdbc.4                   # JDBC Oracle connection string with slash credentials
  - kingfisher.jira.1                   # Jira Domain
  - kingfisher.jira.2                   # Jira Token
  - kingfisher.jotform.1                # Jotform API Key
  - kingfisher.jumpcloud.1              # Jumpcloud API Key
  - kingfisher.kickbox.1                # Kickbox API Key
  - kingfisher.klaviyo.1                # Klaviyo API Key
  - kingfisher.klingai.1                # Kling AI Secret Key
  - kingfisher.langchain.1              # LangSmith Personal Access Token
  - kingfisher.langchain.2              # LangSmith Service Key
  - kingfisher.lark.1                   # LarkSuite Tenant Access Token
  - kingfisher.lark.2                   # LarkSuite User Access Token
  - kingfisher.lark.3                   # LarkSuite App Access Token
  - kingfisher.launchdarkly.1           # LaunchDarkly Access Token
  - kingfisher.launchdarkly.2           # LaunchDarkly Client-side ID
  - kingfisher.line.1                   # Line Messaging API Token
  - kingfisher.linear.1                 # Linear API Key
  - kingfisher.lob.1                    # Lob API Key
  - kingfisher.lob.2                    # Lob Publishable API Key
  - kingfisher.looker.1                 # Looker Base URL
  - kingfisher.looker.2                 # Looker Client ID
  - kingfisher.looker.3                 # Looker Client Secret
  - kingfisher.mailjet.1                # MailJetSMS API Key
  - kingfisher.mailjet.2                # MailJet Basic Auth
  - kingfisher.mandrill.1               # Mandrill API Key
  - kingfisher.mattermost.1             # Mattermost URL
  - kingfisher.mattermost.2             # Mattermost Access Token
  - kingfisher.mattermost.3             # Mattermost Incoming Webhook URL
  - kingfisher.maxmind.1                # MaxMind License Key
  - kingfisher.maxmind.2                # MaxMind Account ID
  - kingfisher.mergify.1                # Mergify Application API Key
  - kingfisher.messagebird.1            # MessageBird API Token
  - kingfisher.microsoftteamswebhook.1  # Microsoft Teams Webhook
  - kingfisher.mistral.1                # Mistral AI API Key
  - kingfisher.monday.1                 # Monday.com API Key
  - kingfisher.mongodb.1                # MongoDB API Private Key
  - kingfisher.mongodb.2                # MongoDB API PUBLIC Key
  - kingfisher.mongodb.3                # MongoDB URI Connection String
  - kingfisher.mongodb.4                # MongoDB Atlas Service Account Token
  - kingfisher.mysql.1                  # MySQL URI with Credentials
  - kingfisher.netlify.1                # Netlify API Key
  - kingfisher.netlify.2                # Netlify API Key
  - kingfisher.ngrok.1                  # Ngrok API Key
  - kingfisher.notion.1                 # Notion Legacy Token
  - kingfisher.notion.2                 # Notion Token
  - kingfisher.notion.3                 # Notion OAuth Refresh Token
  - kingfisher.nvidia.nim.1             # NVIDIA NIM API Key
  - kingfisher.nylas.1                  # Nylas API Key
  - kingfisher.nylas.api_uri.1          # Nylas API URI
  - kingfisher.nytimes.1                # New York Times API Key
  - kingfisher.ollama.1                 # Ollama API Key
  - kingfisher.openrouter.1             # OpenRouter API Key
  - kingfisher.openweather.1            # OpenWeather Map API Key
  - kingfisher.opsgenie.1               # OpsGenie API Key
  - kingfisher.optimizely.1             # Optimizely Personal Access Token
  - kingfisher.orcarouter.1             # OrcaRouter Cyber Inference API Key
  - kingfisher.owlbot.1                 # Owlbot API Key
  - kingfisher.packagecloud.1           # PackageCloud API Key
  - kingfisher.pagerduty.1              # PagerDuty API Key
  - kingfisher.pastebin.1               # Pastebin API Key
  - kingfisher.paypal.1                 # PayPal OAuth Client ID
  - kingfisher.paypal.2                 # PayPal OAuth Secret
  - kingfisher.paystack.1               # Paystack API Key
  - kingfisher.pdflayer.1               # PdfLayer API Key
  - kingfisher.perplexity.1             # Perplexity AI API Key
  - kingfisher.plaid.1                  # Plaid Client ID (helper)
  - kingfisher.plaid.2                  # Plaid Secret (Production)
  - kingfisher.plaid.3                  # Plaid Secret (Sandbox)
  - kingfisher.plaid.4                  # Plaid Access Token (Production)
  - kingfisher.plaid.5                  # Plaid Access Token (Sandbox)
  - kingfisher.planetscale.1            # PlanetScale API Token
  - kingfisher.planetscale.2            # PlanetScale Username
  - kingfisher.posthog.1                # PostHog Project API Key
  - kingfisher.posthog.2                # PostHog Personal API Key
  - kingfisher.prefect.1                # Prefect API Token
  - kingfisher.privkey.1                # Contains encrypted RSA private key
  - kingfisher.privkey.2                # Contains Private Key
  - kingfisher.pubnub.1                 # PubNub Publish Key
  - kingfisher.pubnub.2                 # PubNub Subscription Key
  - kingfisher.pulumi.1                 # Pulumi API Key
  - kingfisher.rabbitmq.1               # RabbitMQ Credential
  - kingfisher.rapidapi.1               # RapidAPI Key
  - kingfisher.readme.1                 # ReadMe API Key
  - kingfisher.recaptcha.1              # reCAPTCHA API Key
  - kingfisher.replicate.1              # Replicate API Token
  - kingfisher.resend.api_key.1         # Resend API Key
  - kingfisher.retellai.api_key.1       # Retell AI API Key
  - kingfisher.riot.1                   # Riot Platform Host
  - kingfisher.riot.2                   # Riot Games API Key
  - kingfisher.runway.1                 # Runway API Key
  - kingfisher.scale.1                  # Scale API Key
  - kingfisher.scale.2                  # Scale Callback Auth Key
  - kingfisher.scalingo.1               # Scalingo API Token
  - kingfisher.scraperapi.1             # ScraperAPI Key
  - kingfisher.sendbird.1               # Sendbird Application ID
  - kingfisher.sendbird.2               # Sendbird API Token
  - kingfisher.sendinblue.1             # Sendinblue API Token
  - kingfisher.sentry.1                 # Sentry Access Token
  - kingfisher.sentry.2                 # Sentry Organization Token
  - kingfisher.sentry.3                 # Sentry User Token
  - kingfisher.sentry.4                 # Sentry DSN
  - kingfisher.shippo.1                 # Shippo API Token
  - kingfisher.shodan.1                 # SHODAN API Key
  - kingfisher.snyk.1                   # Snyk API Key
  - kingfisher.sonarcloud.1             # SonarCloud API Token
  - kingfisher.sslmate.1                # SslMate API Key
  - kingfisher.stabilityai.1            # Stability AI API Key
  - kingfisher.statuspage.1             # Statuspage API Key
  - kingfisher.supabase.1               # Supabase Management Token
  - kingfisher.supabase.2               # Supabase Project API Key
  - kingfisher.supabase.3               # Supabase Project URL
  - kingfisher.tailscale.1              # Tailscale API Key
  - kingfisher.together.1               # Together.ai API Key
  - kingfisher.travisci.1               # Travis CI Token
  - kingfisher.travisci.2               # Travis CI Encrypted Variable
  - kingfisher.typeform.1               # Typeform API Token
  - kingfisher.uri.1                    # URI with Username and Secret
  - kingfisher.vastai.1                 # Vast.ai API Key
  - kingfisher.vercel.1                 # Vercel API Token
  - kingfisher.voyageai.api_key         # Voyage AI API Key
  - kingfisher.wandb.1                  # Weights and Biases API Key
  - kingfisher.yandex.1                 # Yandex API Key
  - kingfisher.yelp.1                   # Yelp API Key
  - kingfisher.zhipu.1                  # Zhipu (BigModel) API Key
  - kingfisher.zohocrm.1               # Zoho CRM API Access Token
  - kingfisher.zuplo.1                  # Zuplo API Key
  # Snaffler-NG parity rules (Windows post-ex, network infra, DB connections)
  - kingfisher.gpp.1                    # Group Policy Preferences cpassword (MS14-025)
  - kingfisher.unattend.1               # Windows Unattend.xml Administrator Password
  - kingfisher.unattend.2               # Windows Unattend.xml AutoLogon Password
  - kingfisher.powershell.1             # PowerShell SecureString Conversion
  - kingfisher.powershell.2             # PowerShell PSCredential Constructor
  - kingfisher.rdp.1                    # RDP File Saved Password
  - kingfisher.wincmd.1                 # Windows Scheduled Task with Credentials (noisy)
  - kingfisher.wincmd.2                 # Windows Net Use with Credentials (noisy)
  - kingfisher.wincmd.3                 # Windows Credential Manager Command (noisy)
  - kingfisher.firefox.1                # Firefox Encrypted Password
  - kingfisher.firefox.2                # Firefox Encrypted Username
  - kingfisher.cisco.1                  # Cisco Enable Password
  - kingfisher.cisco.2                  # SNMP Read-Write Community String
  - kingfisher.cisco.3                  # Cisco PAC Key
  - kingfisher.cisco.4                  # Network Config NVRAM Indicator
  - kingfisher.viewstate.1              # ASP.NET MachineKey Validation Key
  - kingfisher.viewstate.2              # ASP.NET MachineKey Decryption Key
  - kingfisher.dotnet.connstring.1      # .NET Connection String with Password
  - kingfisher.dotnet.connstring.2      # .NET Connection String with Integrated Security
  - kingfisher.sqlddl.1                 # SQL Account Creation with Password
  # kingfisher.s3uri.1 intentionally excluded — identifier-only rule, use --ruleset all
  - kingfisher.dbconn.php.1             # PHP MySQL Connection with Credentials
  - kingfisher.dbconn.php.2             # PHP PostgreSQL Connection with Credentials
  - kingfisher.dbconn.python.1          # Python Database Connection with Credentials
  - kingfisher.dbconn.python.2          # Python Database Connection with DSN String
  - kingfisher.dbconn.perl.1            # Perl DBI Connection with Credentials
  - kingfisher.dbconn.ruby.1            # Ruby DBI Connection with Credentials
  - kingfisher.dbconn.csharp.1          # C# Database Connection Object with Password
  # Credit card number detection rules (all noisy — require --include-noisy)
  - np.ccn.1                         # Credit Card Number (Visa)
  - np.ccn.2                         # Credit Card Number (Mastercard)
  - np.ccn.3                         # Credit Card Number (Amex)
  - np.ccn.4                         # Credit Card Number (Discover)

```
{% endcode %}

</details>

### np.assets

{% code expandable="true" %}
```bash
titus scan /home/kali/titus-lab --ruleset np.assets --output ./assets.ds
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2034).png" alt=""><figcaption></figcaption></figure>

<details>

<summary><strong>Rules used</strong></summary>

{% code expandable="true" %}
```
rulesets:

- id: np.assets

  name: Nosey Parker asset detection rules

  description: |
    The rules included in this set are those that values that detect usually
    non-secret assets, such as public identifiers, public keys, and cloud
    bucket names.


  include_rule_ids:
  - np.age.1          # Age Recipient (X25519 public key)
  - np.arn.1          # Amazon Resource Name
  - np.aws.1          # AWS API Key
  - np.aws.3          # AWS Account ID
  - np.azure.9        # Azure Cognitive Services Host
  - np.firebase.2     # Firebase Cloud Messaging Device Token
  - np.gcs.1          # Google Cloud Storage Bucket
  - np.gcs.2          # Google Cloud Storage Bucket
  - np.github.5       # GitHub Client ID
  - np.google.1       # Google Client ID
  # - np.jwt.1          # JSON Web Token (base64url-encoded)
  - np.linkedin.1     # LinkedIn Client ID
  - np.mapbox.1       # Mapbox Public Access Token
  - np.s3.1           # AWS S3 Bucket (subdomain style)
  - np.s3.2           # AWS S3 Bucket (path style)
  - kingfisher.s3uri.1 # S3/S3A Bucket URI (s3:// protocol)
  - np.segment.1      # Segment Public API Token
  - np.shopify.1      # Shopify Domain
  - np.twitter.1      # Twitter Client ID

```
{% endcode %}

</details>

### np.hashes

{% code expandable="true" %}
```bash
titus scan /home/kali/titus-lab --ruleset np.hashes --output ./hashes.ds
```
{% endcode %}

<figure><img src="../../.gitbook/assets/image (2035).png" alt=""><figcaption></figcaption></figure>

<details>

<summary><strong>Rules Used</strong></summary>

{% code expandable="true" %}
```bash
rulesets:

- id: np.hashes

  name: Nosey Parker password hash rules

  description: |
    This ruleset includes rules that detect various types of password hashes.

    The rules included in this set typically have high precision, or in other words, few false positives.

  include_rule_ids:
  - np.pwhash.1         # Password Hash (bcrypt)
  - np.pwhash.2         # Password Hash (md5crypt)
  - np.pwhash.3         # Password Hash (sha256crypt)
  - np.pwhash.4         # Password Hash (sha256crypt)
  - np.pwhash.5         # Password Hash (Cisco IOS PBKDF2 with SHA256)
  - np.krb5.asrep.23.1  # Password Hash (Kerberos 5, etype 23, AS-REP)

```
{% endcode %}

</details>

### Max Coverage&#x20;

{% code expandable="true" %}
```bash
titus scan <directory> --ruleset all --include-noisy
```
{% endcode %}

**Runs every available detection rule—including aggressive, high-false-positive patterns—for an exhaustive deep-dive audit.**

#### **Noisy Rules**

<table data-search="false"><thead><tr><th width="202.99993896484375">Rule ID</th><th>Rule name</th></tr></thead><tbody><tr><td><code>np.generic.17</code></td><td>Generic Password in JavaScript Object</td></tr><tr><td><code>np.generic.18</code></td><td>Generic Username and Password in JavaScript Object</td></tr><tr><td><code>kingfisher.wincmd.1</code></td><td>Windows Scheduled Task with Credentials</td></tr><tr><td><code>kingfisher.wincmd.2</code></td><td>Windows Net Use with Credentials</td></tr><tr><td><code>kingfisher.wincmd.3</code></td><td>Windows Credential Manager Command</td></tr><tr><td><code>np.ccn.1</code></td><td>Credit Card Number (Visa)</td></tr><tr><td><code>np.ccn.2</code></td><td>Credit Card Number (Mastercard)</td></tr><tr><td><code>np.ccn.3</code></td><td>Credit Card Number (Amex)</td></tr><tr><td><code>np.ccn.4</code></td><td>Credit Card Number (Discover)</td></tr></tbody></table>

### **Titus ruleset comparison**

| Ruleset               | Without --include-noisy | With --include-noisy |
| --------------------- | ----------------------- | -------------------- |
| `--ruleset default`   | 503                     | 512                  |
| `--ruleset np.assets` | 18                      | 18                   |
| `--ruleset np.hashes` | 6                       | 6                    |
| `--ruleset all`       | 535                     | 544                  |

## Diving Deep&#x20;

<table><thead><tr><th width="195.199951171875">Flag</th><th width="103.39996337890625">Default</th><th>What it limits</th></tr></thead><tbody><tr><td><code>--extract</code></td><td>off</td><td>Which container types to open</td></tr><tr><td><code>--extract-max-depth</code></td><td>5</td><td>Nested archive depth</td></tr><tr><td><code>--extract-max-size</code></td><td>10 MB</td><td>Uncompressed size of a single extracted file</td></tr><tr><td><code>--extract-max-total</code></td><td>100 MB</td><td>Total bytes extracted from a single archive</td></tr><tr><td><code>--sqlite-row-limit</code></td><td>1000</td><td>Rows read per SQLite table (<code>0</code> = unlimited)</td></tr></tbody></table>

See the difference&#x20;

<figure><img src="../../.gitbook/assets/image (2039).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2040).png" alt=""><figcaption></figcaption></figure>

## Performance Optimization

<table><thead><tr><th width="160.60003662109375">Flag</th><th>What it does</th></tr></thead><tbody><tr><td><code>--workers &#x3C;n></code></td><td>Controls the number of parallel scan workers responsible for applying secret detection rules (default: number of CPUs).</td></tr><tr><td><code>--readers &#x3C;n></code></td><td>Controls the number of parallel file readers responsible for reading file contents (<code>0</code> = number of CPUs).</td></tr><tr><td><code>--incremental</code></td><td>Improves repeated scanning performance by skipping blobs already scanned in the existing datastore.</td></tr></tbody></table>

## Output Formats&#x20;

<table data-search="false"><thead><tr><th width="181.39996337890625">Flag</th><th>What it does</th></tr></thead><tbody><tr><td><code>--format human</code></td><td>Displays human-readable scan results in the terminal (default).</td></tr><tr><td><code>--format json</code></td><td>Generates machine-readable JSON output suitable for automation, scripting, and processing with tools such as <code>jq</code>.</td></tr><tr><td><code>--format sarif</code></td><td>Generates SARIF (Static Analysis Results Interchange Format) output suitable for CI/CD pipelines and supported IDE integrations.</td></tr><tr><td><code>--output &#x3C;path></code></td><td>Specifies the location of the datastore where scan results are stored.</td></tr><tr><td><code>--output :memory:</code></td><td>Uses an in-memory datastore without persisting it to disk.</td></tr><tr><td><code>--output :auto:</code></td><td>Automatically generates the datastore name based on the scan target.</td></tr><tr><td><code>--store-blobs</code></td><td>Preserves the original scanned file contents inside the datastore's <code>blobs/</code> directory.</td></tr><tr><td><code>--context-lines &#x3C;n></code></td><td>Controls the number of surrounding lines displayed for each detected secret (default: <code>3</code>, <code>0</code> disables surrounding context).</td></tr></tbody></table>



## Other things (No impact on findings)

* **Examples**: Pattern that should match. used for test cases. but have no impact in run time of titus.&#x20;
* **Negative examples**: Pattern that should not match. again used for test cases.&#x20;
* **References**: List links that explains the format or service the rule is for. For personal understanding&#x20;
* **Categories**: Labels the kind of thing a rule detects. For personal&#x20;



