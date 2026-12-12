
# CentralIntelligence

**Automated Domain OSINT & Reconnaissance Tool**

CentralIntelligence is a Bash-based OSINT tool designed to automate domain intelligence gathering and reconnaissance.

It collects publicly available information about a target domain, including WHOIS/RDAP data, DNS records, subdomains, Certificate Transparency records, and historical URLs.

By default, CentralIntelligence operates in **passive reconnaissance mode**. Optional active HTTP probing and vulnerability template scanning can be enabled when explicitly authorized.

---

## Features

- **WHOIS & RDAP Lookup**
  - Collect domain registration information.
  - Retrieve registration data through public RDAP endpoints.
  - Extract nameservers, domain status, events, and entity information.

- **DNS Enumeration**
  - A, AAAA, MX, NS, SOA, TXT, and CAA records.
  - DNSKEY and DS records.
  - DNS-based email security records.

- **Email Security Analysis**
  - DMARC record discovery.
  - MTA-STS record discovery.
  - SMTP TLS reporting record discovery.
  - Common DKIM selector checks.

- **Certificate Transparency**
  - Collect certificate records from crt.sh.
  - Extract hostnames from certificate entries.
  - Normalize and deduplicate discovered subdomains.

- **Passive Subdomain Enumeration**
  - Subfinder integration.
  - OWASP Amass integration.
  - Merge discovered hostnames into a unified list.

- **DNS Resolution**
  - Resolve discovered hostnames.
  - Collect A, AAAA, and CNAME information using dnsx.

- **Historical URL Discovery**
  - Collect historical and publicly indexed URLs using gau.
  - Include discovered subdomains where supported.

- **Optional HTTP Probing**
  - HTTP/HTTPS endpoint discovery using ProjectDiscovery httpx.
  - HTTP status code collection.
  - Page title extraction.
  - Technology detection.
  - Host redirect following.

- **Optional Vulnerability Scanning**
  - Nuclei template-based scanning.
  - Severity filtering.
  - Configurable request rate and concurrency.
  - Excludes intrusive, fuzzing, brute-force, and DoS template categories.

- **Automated Reporting**
  - Structured output directories.
  - Execution logs.
  - Collection summary.
  - JSON execution manifest.

---

## Collection Architecture

CentralIntelligence follows a staged reconnaissance workflow.

```text
                  Target Domain
                       |
                       v
              Domain Validation
                       |
                       v
              Scope & Metadata
                       |
          +------------+------------+
          |            |            |
          v            v            v
        WHOIS         DNS          RDAP
          |            |            |
          +------------+------------+
                       |
                       v
             Certificate Transparency
                       |
                       v
             Passive Subdomain Discovery
                 /          \
                v            v
            Subfinder      Amass
                 \          /
                  \        /
                       |
                       v
               Hostname Aggregation
                       |
                       v
                  DNS Resolution
                       |
                       v
              Historical URL Discovery
                       |
                       v
              +-------------------+
              | Optional Active   |
              | HTTP Probing      |
              +-------------------+
                       |
                       v
              +-------------------+
              | Optional Nuclei   |
              | Template Scanning |
              +-------------------+
                       |
                       v
                Result Collection
                       |
                       v
              Automated Reporting
```

---

## Requirements

CentralIntelligence is designed for Kali Linux and Debian-based distributions.

### System Requirements

- Kali Linux or Debian-based Linux distribution
- Bash
- Coreutils
- GNU timeout (recommended)

### Required / Optional Tools

The script automatically checks the availability of the following tools and skips individual collection steps when dependencies are missing.

| Tool | Purpose |
|---|---|
| `dig` | DNS enumeration |
| `whois` | WHOIS lookup |
| `curl` | HTTP requests and RDAP queries |
| `jq` | JSON processing |
| `python3` | Environment dependency |
| `subfinder` | Passive subdomain enumeration |
| `amass` | Passive subdomain enumeration |
| `dnsx` | DNS resolution |
| `httpx` | HTTP probing |
| `gau` | Historical URL collection |
| `nuclei` | Optional vulnerability scanning |

Nuclei is only required when using `--active-scan`.

### Install Basic Dependencies

```bash
sudo apt update

sudo apt install -y \
    bash \
    coreutils \
    curl \
    dnsutils \
    whois \
    jq \
    python3
```

ProjectDiscovery tools and other external utilities must be installed separately.

Make sure the installed binaries are accessible through your system's `PATH`.

**Note:** For HTTP probing, use ProjectDiscovery's `httpx`, not the unrelated Python package with the same name.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/G01d3nW01f/CentralIntelligence.git

cd CentralIntelligence
```

Make the script executable:

```bash
chmod +x CentralIntelligence.sh
```

Verify the installation:

```bash
./CentralIntelligence.sh --help
```

Check the version:

```bash
./CentralIntelligence.sh --version
```

---

## Usage

Basic syntax:

```bash
./CentralIntelligence.sh -d example.com [options]
```

### Available Options

| Option | Description |
|---|---|
| `-d, --domain DOMAIN` | Target domain (required) |
| `-o, --out DIR` | Custom output directory |
| `--active-http` | Enable HTTP probing using httpx |
| `--active-scan` | Enable HTTP probing followed by Nuclei scanning |
| `--nuclei-rate N` | Nuclei requests per second (default: 5) |
| `--nuclei-concurrency N` | Nuclei concurrency (default: 10) |
| `--timeout SECONDS` | Per-command timeout (default: 900 seconds) |
| `-h, --help` | Display help information |
| `-V, --version` | Display version information |

---

## Examples

### 1. Passive OSINT (Default)

Run a standard passive reconnaissance operation:

```bash
./CentralIntelligence.sh -d example.com
```

This mode collects publicly available domain intelligence without actively probing discovered HTTP hosts.

### 2. Passive OSINT + HTTP Probing

Enable HTTP endpoint discovery:

```bash
./CentralIntelligence.sh -d example.com --active-http
```

HTTPX will send HTTP requests to discovered hosts and collect:

- HTTP status codes
- Page titles
- Technology fingerprints
- Redirect information

### 3. Full Reconnaissance with Nuclei

Enable HTTP probing followed by Nuclei template scanning:

```bash
./CentralIntelligence.sh -d example.com --active-scan
```

Nuclei targets are restricted to URLs confirmed by HTTPX.

### 4. Custom Output Directory

Specify a custom directory for collected results:

```bash
./CentralIntelligence.sh -d example.com -o ./results/example
```

### 5. Customize Nuclei Parameters

Set the Nuclei request rate and concurrency:

```bash
./CentralIntelligence.sh -d example.com \
    --active-scan \
    --nuclei-rate 10 \
    --nuclei-concurrency 20
```

### 6. Customize Command Timeout

Set the maximum execution time for individual commands:

```bash
./CentralIntelligence.sh -d example.com --timeout 1800
```

---

## Output Structure

CentralIntelligence automatically generates a structured directory for each execution.

Default directory naming:

```text
CentralIntelligence_<domain>_<timestamp>/
```

Directory structure:

```text
CentralIntelligence_example.com_20261212_120000/
|
+-- metadata/
|   +-- run-info.txt
|   +-- scope.txt
|
+-- dns/
|   +-- A.txt
|   +-- AAAA.txt
|   +-- MX.txt
|   +-- NS.txt
|   +-- SOA.txt
|   +-- TXT.txt
|   +-- CAA.txt
|   +-- DNSKEY.txt
|   +-- DS.txt
|
+-- whois/
|   +-- whois.txt
|   +-- rdap.json
|   +-- rdap-summary.json
|
+-- subdomains/
|   +-- crtsh.json
|   +-- crtsh.txt
|   +-- subfinder.txt
|   +-- amass-passive.txt
|   +-- all-candidates.txt
|   +-- hosts.txt
|   +-- resolved.txt
|
+-- web/
|   +-- gau-urls.txt
|   +-- httpx-urls.txt
|   +-- httpx-details.txt
|   +-- nuclei-findings.txt
|
+-- mail/
|   +-- _dmarc.example.com.txt
|   +-- _mta-sts.example.com.txt
|   +-- _smtp._tls.example.com.txt
|   +-- dkim_default.txt
|   +-- dkim_selector1.txt
|   +-- ...
|
+-- logs/
|   +-- run.log
|
+-- reports/
    +-- summary.txt
    +-- manifest.json
```

Some files are generated only when their corresponding tools are installed or collection modes are enabled.

---

## Reports

After execution, CentralIntelligence generates an automated summary report.

### Summary Report

Location:

```text
reports/summary.txt
```

The report includes:

- Target domain
- Execution completion time
- Collection mode
- Number of discovered subdomain candidates
- DNS resolution result count
- Certificate Transparency result count
- Subfinder results
- Amass results
- Historical URL count
- HTTPX results
- Nuclei findings
- Output file locations
- Interpretation notes

### JSON Manifest

Location:

```text
reports/manifest.json
```

When `jq` is available, a machine-readable execution manifest is generated.

Example structure:

```json
{
  "tool": "CentralIntelligence",
  "version": "1.0.0",
  "domain": "example.com",
  "completed": "2026-12-12T12:00:00+00:00",
  "output": "/path/to/results",
  "mode": "passive"
}
```

The values above are illustrative.

---

## Execution Modes

CentralIntelligence supports three collection modes.

| Mode | Passive OSINT | HTTPX | Nuclei |
|---|---|---|---|
| Default | Yes | No | No |
| `--active-http` | Yes | Yes | No |
| `--active-scan` | Yes | Yes | Yes |

### Passive Mode

The default mode performs information gathering using public information sources and DNS queries.

It does not actively probe discovered HTTP hosts.

### Active HTTP Mode

Enables HTTP probing against discovered hostnames using ProjectDiscovery httpx.

### Active Scan Mode

Enables HTTP probing and subsequent Nuclei template scanning.

Nuclei is configured with:

- Severity: `info,low,medium,high,critical`
- Default request rate: `5 requests/second`
- Default concurrency: `10`
- Batch size: `5`
- Excluded template tags: `dos,fuzz,bruteforce,intrusive`

Request rate and concurrency can be customized through command-line options.

---

## Environment Variables

The following environment variables can be used to configure default execution parameters:

| Variable | Description | Default |
|---|---|---|
| `CI_NUCLEI_RATE` | Nuclei requests per second | `5` |
| `CI_NUCLEI_CONCURRENCY` | Nuclei concurrency | `10` |
| `CI_TIMEOUT` | Per-command timeout in seconds | `900` |

Example:

```bash
export CI_NUCLEI_RATE=10
export CI_NUCLEI_CONCURRENCY=20
export CI_TIMEOUT=1800

./CentralIntelligence.sh -d example.com --active-scan
```

Command-line options override the corresponding environment variable defaults.

---

## Important Notes & Limitations

- Missing dependencies cause individual collection steps to be skipped.
- Collection results depend on the availability and accuracy of external information sources.
- Subdomain enumeration results may contain outdated or inactive hostnames.
- DNS resolution may be affected by wildcard DNS and transient records.
- Certificate Transparency records may include historical or third-party infrastructure.
- Historical URLs may be outdated or inaccessible.
- Common DKIM selector checks are not exhaustive.
- A discovered hostname does not prove that the host is live or authorized for testing.
- Nuclei findings may contain false positives and require manual validation.
- A successful collection does not guarantee complete coverage of the target domain.
- Passive collection still communicates with public information services and DNS infrastructure.

---

## Security & Legal Disclaimer

**CentralIntelligence is intended for authorized security research, OSINT investigations, and defensive reconnaissance.**

Only use this tool against domains and infrastructure that you own or have explicit permission to investigate.

Important considerations:

- Default operation is passive collection.
- `--active-http` sends HTTP requests to discovered hosts.
- `--active-scan` performs additional template-based requests through Nuclei.
- Discovered subdomains may belong to third-party hosting providers or services.
- Discovery of an asset does not grant permission to scan or test it.
- Always verify the authorized scope before enabling active features.

The author assumes no responsibility for misuse, unauthorized access, or damage resulting from the use of this software.

By using CentralIntelligence, you agree to comply with applicable laws, regulations, and authorization requirements.

---

## Version

**Current Version:** `1.0.0`

---

## Author

**CentralIntelligence**

Automated Domain OSINT & Reconnaissance Tool.

---

## License

A license has not yet been specified.

Add a `LICENSE` file to the repository before distributing the project under a particular open-source license.
