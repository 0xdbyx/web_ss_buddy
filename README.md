# web_ss_buddy

Capture the full Chromium window, including native HTTP Basic and Digest sign-in dialogs. Browse screenshots in an offline HTML report.

Vibe coded this to help with web enumeration, especially when working with a large number of live web services. After identifying valid web targets, this tool helps screen capture what each target looks like in a browser.

## Install

Use Debian or Kali with Python 3.10 or newer.

```sh
sudo apt install git pipx chromium xvfb xauth scrot fonts-dejavu-core fonts-droid-fallback
git clone https://github.com/0xdbyx/web_ss_buddy.git
cd web_ss_buddy
pipx install .
web-ss-buddy --doctor
```

If the shell can't find the command, run `pipx ensurepath` and open a new terminal.

## Usage

Put one HTTP(S) URL per line in `urls.txt`.

```sh
web-ss-buddy urls.txt
web-ss-buddy urls.txt --all-formats -o review.html
```

The default is `report.html`. Keep its `screenshots/` folder beside it.

### Optional httpx input

Pass ProjectDiscovery `httpx` text output directly. To generate it, start with a hostname list in `hosts.txt`.

```sh
httpx -list hosts.txt -ports http:80,https:443,http:8080,https:8443 \
  -status-code -title -tech-detect -no-color -disable-update-check -output live_web.txt
web-ss-buddy live_web.txt
```

## Flags

| Flag | What it does |
| --- | --- |
| `-o PATH`, `--output PATH` | Set the report filename or filename stem. By itself, `-o report.pdf` writes PDF and CSV. |
| `--format FORMAT` | Select `html`, `pdf`, `xlsx`, or `csv`. Repeat to select several. |
| `--all-formats` | Write all four report formats from one capture run. |
| `--csv PATH` | Also write a CSV to the specified path. |
| `--width PX`, `--height PX` | Set the screenshot size. Default is 1366 × 768. |
| `--wait SECONDS` | Let the browser settle before capturing. Default is 10 seconds. |
| `--timeout SECONDS` | Set the navigation deadline. Default is 20 seconds. |
| `--user-agent TEXT` | Set a custom Chromium User-Agent. |
| `--ignore-cert-errors` | Allow HTTPS pages with invalid certificates. |
| `--skip-invalid` | Skip malformed input lines and continue. |
| `--browser-executable PATH` | Use a specific Chromium binary. |
| `--install-browser` | Install Playwright-managed Chromium. |
| `--doctor` | Check for Chromium, Xvfb, xauth, and scrot. |
| `--version` | Print the installed version. |
| `-h`, `--help` | Show command-line help. |

Use `--format pdf -o review.pdf` for PDF alone.
