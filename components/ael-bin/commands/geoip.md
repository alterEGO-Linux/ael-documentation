<!--
# geoip - utility using ip-api.com for geolocation.
# -----------------------------------------------------------------------------
# Author      : Pascal Malouin (https://github.com/EGOUID0)
# Created     : 2026-11-19
# Assisted by : ChatGPT (OpenAI)
# Project     : https://github.com/alterEGO-Linux
-->

# geoip

A lightweight Python command-line utility for retrieving IP address geolocation and network information using [ip-api.com](https://ip-api.com/).

Part of the [alterEGO Linux (AEL)](https://github.com/alterEGO-Linux) ecosystem.

## Features

- Geolocate individual IPv4 and IPv6 addresses.
- Process multiple IP addresses from a file or standard input.
- Display results in aligned, human-readable tables.
- Export results as CSV or TSV.
- Customize output fields.
- Identify invalid, private, and non-global IP addresses.
- Automatically limit API requests to 40 per minute.
- Handle API and network errors without interrupting batch processing.
- Support Unix pipelines and output redirection.

## Requirements

- Python 3.9 or newer
- Python package: `requests`
- Internet connection

Install the dependency:

```bash
python -m pip install requests
```

## Installation

Clone the repository:

```bash
git clone https://github.com/alterEGO-Linux/geoip.git
cd geoip
```

Make the script executable:

```bash
chmod +x geoip
```

Optionally, install it in your local executable directory:

```bash
install -Dm755 geoip ~/.local/bin/geoip
```

Ensure `~/.local/bin` is included in your `PATH`.

## Usage

```text
geoip [-h] [-f FILE | -i IP] [-o OUTPUT] [--format {table,csv,tsv}]
```

### Options

| Option | Description |
|---|---|
| `-h`, `--help` | Display help information |
| `-i`, `--ip` | Query a single IP address |
| `-f`, `--file` | Read IP addresses from a file |
| `-o`, `--output` | Select comma-separated output fields |
| `--format` | Output format: `table`, `csv`, or `tsv` |

The default output format is `table`.

When neither `--ip` nor `--file` is specified, IP addresses are read from standard input.

## Examples

### Query a single IP address

```bash
geoip -i 8.8.8.8
```

### Query multiple IP addresses

Create a file named `ips.txt`:

```text
8.8.8.8
1.1.1.1
9.9.9.9
192.168.1.1
```

Run:

```bash
geoip -f ips.txt
```

Blank lines and lines beginning with `#` are ignored.

### Select specific fields

```bash
geoip -i 8.8.8.8 -o query,country,city,isp
```

### Export to CSV

```bash
geoip -f ips.txt --format csv > results.csv
```

CSV output uses standard quoting and preserves complete field values.

### Export to TSV

```bash
geoip -f ips.txt --format tsv > results.tsv
```

TSV is particularly useful when working with Unix command-line utilities.

### Read from standard input

```bash
cat ips.txt | geoip
```

Or:

```bash
printf '8.8.8.8\n1.1.1.1\n' | geoip
```

### Use in Unix pipelines

Extract IP addresses and countries:

```bash
geoip -f ips.txt \
    -o query,country \
    --format tsv |
    cut -f1,2
```

Find unique countries:

```bash
geoip -f ips.txt \
    -o country \
    --format tsv |
    tail -n +2 |
    sort -u
```

## Output fields

By default, `geoip` returns the following fields:

| Field | Description |
|---|---|
| `query` | Queried IP address |
| `city` | City |
| `regionName` | Region or province |
| `country` | Country |
| `lat` | Latitude |
| `lon` | Longitude |
| `timezone` | Time zone |
| `isp` | Internet service provider |
| `org` | Organization |
| `as` | Autonomous system information |
| `mobile` | Mobile network indicator |
| `proxy` | Proxy, VPN, or Tor indicator |
| `hosting` | Hosting or data center indicator |

Additional fields supported by ip-api.com can be requested using `--output`.

Example:

```bash
geoip -i 8.8.8.8 \
    -o query,countryCode,regionName,zip,isp,as
```

See the [ip-api.com documentation](https://ip-api.com/docs/api:json) for the complete field reference.

## Output formats

### Table (default)

Designed for interactive terminal use.

- Fixed-width columns
- Aligned output
- Long values truncated with an ellipsis
- Header row included

### CSV

Designed for spreadsheets and automated processing.

- Comma-separated values
- Standard CSV quoting
- Complete values without truncation
- Header row included

### TSV

Designed for Unix pipelines.

- Tab-separated values
- Complete values without truncation
- Header row included

## Error handling

The utility validates each IP address before contacting the API.

| Error | Description |
|---|---|
| `INVALID` | Input is not a valid IP address |
| `PRIVATE/LOCAL` | Address is not globally routable |
| `REQUEST ERROR` | HTTP, connection, or timeout failure |
| API error message | Error reported by ip-api.com |

Invalid and non-global addresses are handled locally without contacting the API.

Errors appear in the output using the selected format. Network exception details are also written to standard error (`stderr`).

This allows CSV and TSV output to remain parseable even when individual requests fail.

## API rate limiting

The free ip-api.com endpoint limits requests to 45 per minute.

`geoip` uses a conservative limit of **40 requests per minute**, with a minimum interval of 1.5 seconds between requests.

Only actual API requests are rate-limited. Invalid and private addresses are processed immediately.

The script does not currently implement automatic retries for HTTP 429 responses.

## Limitations

- IP geolocation is approximate and does not identify a device's precise physical location.
- The free ip-api.com endpoint uses HTTP rather than HTTPS.
- API availability and usage restrictions are determined by ip-api.com.
- The utility processes addresses sequentially.
- Hostnames and CIDR ranges are not supported as input.
- Table output may truncate long values.

**Privacy note:** Because the free API uses unencrypted HTTP, avoid submitting sensitive IP address lists when confidentiality is required.

## Resources

- [AEL//documentation](https://github.com/alterEGO-Linux/ael-documentation)
- [AEL//bin](https://github.com/alterEGO-Linux/ael-bin)
