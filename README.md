<div align="center">
   <a href="https://github.com/coffinxp/loxs"><img src="https://github.com/user-attachments/assets/9fadee1e-a33c-46e3-9eca-c04aa47a443e" hight="225" width="450" align="center"/></a>
</div>

<br>
<br>
<br>

<div align="center">
   
|Loxs|Multi Vulnerability Scanner|for web application|
|----------------|--------------|-------------|
| `L`| `=`| `Local File Inclusion (LFI)`|
| `O`| `=`| `Open Redirection (OR)`|
| `X`| `=`| `Cross Site Scripting (XSS)`|
| `S`| `=`| `Structured Query Language Injection (SQLi)`|
|    |    | `Carriage Return Line Feed Injection (CRLF)`|

> **Loxs** is an easy-to-use tool that finds web issues like `LFI` - `OR` - `SQLi` - `XSS` - `CRLF`. <br><br> *`Made by`* - [`AnonKryptiQuz`](https://github.com/AnonKryptiQuz) x [`Coffinxp`](https://github.com/coffinxp) x [`HexShad0w`](https://github.com/HexShad0w) x [`Naho`](https://github.com/Naho666) x [`1hehaq`](https://github.com/1hehaq) x [`Hghost010`](https://github.com/Hghost0x00)!

</div>

<hr>

<br>
<br>
<br>


| Features                          | About                                                                       |
|-----------------------------------|-----------------------------------------------------------------------------|
| `LFI Scanner`                     | Detect Local File Inclusion vulnerabilities.                                |
| `OR Scanner`                      | Identify Open Redirect vulnerabilities.                                     |
| `SQL Scanner`                     | Detect SQL Injection vulnerabilities.                                       |
| `XSS Scanner`                     | Identify Cross-Site Scripting vulnerabilities.                              |
| `CRLF Scanner`                    | Detect Carriage Return Line Feed Injection vulnerabilities.                 |
| `Multi-threaded Scanning`         | Improved performance through multi-threading.                               |
| `Customizable Payloads`           | Adjust payloads to suit specific targets.                                   |
| `Success Criteria`                | Modify success detection criteria for specific use cases.                   |
| `Command-line Interface`          | Simple and powerful CLI for automation and scripting.                       |
| `Save Vulnerable URLs`            | Option to save vulnerable URLs to a file for future reference.              |
| `HTML Report Generation`          | Generates a detailed HTML report of found vulnerabilities.                  |
| `Flexible Scanning Modes`         | Choose between single URL or batch scanning from files.                     |
<!-- | `Share HTML Report via Telegram`  | Share HTML vulnerability reports directly through Telegram.                 | -->

<br>
<hr>
<br>
<br>

| Language                          | Packages                                                                    |
|-----------------------------------|-----------------------------------------------------------------------------|
| ***Python***| `Python 3.x` `webdriver_manager` `selenium` `aiohttp` `beautifulsoup4` `colorama` `rich` `requests` `gitpython` `prompt_toolkit` `pyyaml` `Flask`|

<br>
<hr>
<br>

## Installation

### Clone the repository

```bash
git clone https://github.com/coffinxp/loxs.git
```
```bash
cd loxs
```

### Install the requirements

```bash
pip3 install -r requirements.txt
```
### Run the Script

```bash
# Show help and available commands
python3 loxs.py --help

# Show help for specific scanner
python3 loxs.py lfi --help
```

## Usage Examples

### LFI Scanner
```bash
# Scan single URL
python3 loxs.py lfi -u "https://example.com/?file=" -p payloads/lfi.txt

# Scan multiple URLs from file
python3 loxs.py lfi -uf urls.txt -p payloads/lfi.txt

# Custom success criteria and threads
python3 loxs.py lfi -u "https://example.com/?file=" -p payloads/lfi.txt -sc "root:,admin:" -t 10

# Generate HTML report
python3 loxs.py lfi -uf urls.txt -p payloads/lfi.txt -o report.html
```

### Open Redirect Scanner
```bash
# Scan single URL
python3 loxs.py or -u "https://example.com/?redirect=" -p payloads/or.txt

# Scan multiple URLs with custom threads
python3 loxs.py or -uf urls.txt -p payloads/or.txt -t 8
```

### SQLi Scanner
```bash
# Scan single URL
python3 loxs.py sqli -u "https://example.com/?id=1" -p payloads/sqli/generic.txt

# Scan with authentication cookie
python3 loxs.py sqli -uf urls.txt -p payloads/sqli/generic.txt -c "session=abc123"

# Sequential mode (0 threads)
python3 loxs.py sqli -u "https://example.com/?id=1" -p payloads/sqli/generic.txt -t 0
```

### XSS Scanner
```bash
# Scan single URL
python3 loxs.py xss -u "https://example.com/?q=" -p payloads/xss.txt

# Custom alert timeout
python3 loxs.py xss -uf urls.txt -p payloads/xss.txt --timeout 1.0

# Generate HTML report
python3 loxs.py xss -u "https://example.com/?search=" -p payloads/xss.txt -o xss_report.html
```

### CRLF Scanner
```bash
# Scan single URL (payloads auto-generated)
python3 loxs.py crlf -u "https://example.com/redirect?url="

# Scan multiple URLs
python3 loxs.py crlf -uf urls.txt -t 8

# Generate HTML report
python3 loxs.py crlf -uf urls.txt -o crlf_report.html
```

### Update Tool
```bash
python3 loxs.py update
```

----

## Command-Line Options

| Option | Description | Available In |
|--------|-------------|--------------|
| `-u, --url` | Single URL to scan | All scanners |
| `-uf, --url-file` | File containing URLs (one per line) | All scanners |
| `-p, --payloads` | Path to payloads file | LFI, OR, SQLi, XSS |
| `-sc, --success-criteria` | Success criteria patterns (comma-separated) | LFI only |
| `-c, --cookie` | Cookie string for authenticated requests | SQLi only |
| `-t, --threads` | Number of concurrent threads (default: 5) | All scanners |
| `--timeout` | Timeout for alert detection in seconds (default: 0.5) | XSS only |
| `-o, --output` | Output filename for HTML report | All scanners |

----

| Customization              |                                                                                          |
|----------------------------|------------------------------------------------------------------------------------------|
| Custom Payloads            | Modify or create payload files for different vulnerability types to target specific apps.|
| Success Criteria           | Adjust the tool's success patterns to more accurately detect successful exploitations (LFI). |
| Concurrent Threads         | Control the number of threads used during the scan for performance optimization.         |
| HTML Reports               | Generate detailed HTML reports of vulnerabilities found using `-o` option.               |


----

### Chrome Installation

```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

```bash
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

- If you encounter any errors during installation, use the following command:

```bash
sudo apt -f install
```

```bash
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

----

### Chrome Driver Installation

```bash
wget https://storage.googleapis.com/chrome-for-testing-public/128.0.6613.119/linux64/chromedriver-linux64.zip
```
```bash
unzip chromedriver-linux64.zip
```
```bash
cd chromedriver-linux64 
```
```bash
sudo mv chromedriver /usr/bin
```
<hr>

> [!WARNING]  
> Loxs is intended for educational and ethical hacking purposes only. It should only be used to test systems you own or have explicit permission to test. Unauthorized use of third-party websites or systems without consent is illegal and unethical.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/9ec3fed0-45ff-4cb3-988c-f8cd66e85082">
</p>


<br>




